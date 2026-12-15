---
name: "principle-rate-of-change"
description: "Rate of Change — one lifetime per type; keep volatile policy out of stable mechanism and resolve run-constant facts once. Load when a type holds both configuration and runtime state, when deciding where a resolved fact is pinned, or when splitting a module edited on two schedules"
type: "principle"
scope: "global"
---

# Rate of Change (Group by Lifetime, Split What Changes Apart)

## Rule

Things that change at the same rate belong together. Things that change at different rates belong apart, even
when they are about the same subject. "Rate" is measured two ways: how often a **value** is replaced at
runtime, and how often a **line of code** is edited across releases.

1. **One lifetime per type.** Values fixed at startup, values refreshed periodically, and values that live for
   one request or one range are three lifetimes and belong in three types. A type that mixes them has to be
   reasoned about at the fastest rate it contains, and its slow fields acquire an `Option` or a lock they did
   not need.
2. **Resolve a fact at the rate the fact changes, once.** A decision that is fixed for a run is made once at
   the start of the run and carried as a value. Re-deriving it inside a loop means a change landing mid-run
   can be observed halfway through, and the same input stops producing the same output.
3. **Volatile policy does not live inside stable mechanism.** A decoder for a format that has not moved in a
   year, and rules that move every release, are edited by different people for different reasons. Keep the
   rules out of the decoder and pass it the decoded value.
4. **Rate decides what is cohesive.** This principle overrides topical grouping: two things about the same
   subject that change on different schedules are two concerns, and two near-identical things that change on
   different schedules were never one fact, whatever `principle-dry-wet` would say about the duplication.
5. **Use history as evidence, not intuition.** A file where half the lines were last touched this month and
   half two years ago is naming its own seam. That signal is real; "this might change one day" is not.

## Examples

1. **One lifetime per type**
   A extractor holding its deploy-time settings, its process-lifetime resources, and its per-range bookkeeping in
   one struct.

```rust
// ❌ Bad — three lifetimes in one type. The two per-range fields are meaningless
// between jobs, so they are `Option`, and every method that touches them carries an
// unwrap or a "no range running" branch. Worse, the whole struct is behind a `Mutex`
// because two of eight fields mutate, so unrelated jobs serialize on the settings.
pub struct Extractor {
    poll_interval: Duration,   // fixed at startup
    max_mem: MemoryPoolSize,   // fixed at startup
    data_store: DataStore,     // process lifetime
    registry: TableRegistry,// process lifetime
    current_range: Option<RangeId>, // one range
    rows_written: u64,              // one range
}
```

```rust
// ✅ Good — three types, three lifetimes. `RangeRun` is constructed per range, so its
// fields are never absent and never need a lock; `Extractor` is cloneable and shared
// because nothing in it mutates; `Config` is read once and never again.
pub struct Config {
    pub poll_interval: Duration,
    pub max_mem: MemoryPoolSize,
}

#[derive(Clone)]
pub struct Extractor {
    pub data_store: DataStore,
    pub registry: TableRegistry,
}

pub struct RangeRun {
    pub job_id: RangeId,
    pub rows_written: u64,
}
```

2. **Resolve once, at the rate the fact changes**
   Which revision of a table a run reads is fixed for that run; the object store handle is fixed for the
   process.

```rust
// ❌ Bad — the active revision is looked up per batch, from a handle that outlives
// the run. A deploy landing mid-run moved the tail of the output to a new revision
// while the head was still on the old one, and the run reported success.
async fn write_all(
    ctx: &ExecCtx,
    table: PhysicalTableId,
    batches: Batches,
) -> Result<(), RunError> {
    while let Some(batch) = batches.next().await {
        let revision = ctx.catalog.active_revision(table).await?;
        ctx.data_store.append(revision, batch).await?;
    }
    Ok(())
}
```

```rust
// ✅ Good — the revision is resolved once where the run is set up and carried as a
// value; the context holds only what lives as long as the process. The run is
// reproducible, and the loop cannot observe a change it was not built for.
async fn write_all(
    ctx: &ExecCtx,
    revision: PhysicalTableRevision,
    batches: Batches,
) -> Result<(), RunError> {
    while let Some(batch) = batches.next().await {
        ctx.data_store.append(revision, batch).await?;
    }
    Ok(())
}
```

3. **Volatile policy out of stable mechanism**
   A block decoder and the rules deciding which transactions are worth keeping.

```rust
// ❌ Bad — the eligibility rules live inside the decoder, so every rule change edits
// the one function that must not break, and the decoder's tests grow a fixture per
// rule. A skip-list tweak shipped a panic on empty logs because the reviewer was
// reading the policy, not the parsing.
pub fn decode_block(raw: &RawBlock) -> Result<Block, DecodeError> {
    let mut txs = Vec::new();
    for raw_tx in raw.transactions() {
        let tx = Transaction::decode(raw_tx)?;
        if tx.value.is_zero() && tx.logs[0].topics.is_empty() {
            continue;
        }
        if SKIPPED_CONTRACTS.contains(&tx.to) {
            continue;
        }
        txs.push(tx);
    }
    Ok(Block { header: Header::decode(raw.header())?, transactions: txs })
}
```

```rust
// ✅ Good — the decoder only decodes and is edited when the format moves. The policy
// is a separate function over decoded values, edited every release, with its own
// tests and no way to corrupt parsing.
pub fn decode_block(raw: &RawBlock) -> Result<Block, DecodeError> {
    let transactions = raw
        .transactions()
        .map(Transaction::decode)
        .collect::<Result<Vec<_>, _>>()?;
    Ok(Block { header: Header::decode(raw.header())?, transactions })
}

/// Drop transactions the table does not index.
pub fn retain_indexable(block: &mut Block) {
    block.transactions.retain(|tx| !tx.is_empty_transfer() && !SKIPPED_CONTRACTS.contains(&tx.to));
}
```

## Why It Matters

A type is only as easy to reason about as its fastest-changing field. Put one mutable counter beside seven
immutable settings and the whole type needs a lock, loses `Clone`, and can no longer be shared; every reader
of the settings now pays for a field they never touch. The `Option` fields are the visible symptom: a field
that is absent outside one phase is a lifetime that wanted its own type, and the phase invariant it should
have carried is instead re-checked at every use.

Re-deriving a slow-changing fact at a fast rate is the version that costs data rather than legibility. A value
that was constant for the whole of a run in testing is not constant in production, where deploys and config
reloads land mid-run, and the failure is a run that is internally inconsistent rather than one that stops.

The code side is paid in review. When volatile rules sit inside stable mechanism, every routine policy edit
arrives as a diff against parsing code, and the reviewer either reads the mechanism again or waves the change
through. Separated, the same edit touches a file whose tests are about exactly that question.

## Pragmatism Caveat

Rates are estimates, and splitting on a predicted rate is the same mistake as extracting a premature
abstraction. Split when the two rates are **structural** (per-request against process lifetime, build-time
against runtime) or when history already shows them, not because a field looks like it might churn. A type
holding two settings that have never moved independently is one concern until proven otherwise.

Splitting also has a price, and it is threading. If separating a value means passing it through five layers
that have no interest in it, the split may cost more than the coupling it removes; keep them together and say
why in a comment at the type. The same applies where a lifetime split would buy nothing: a small struct built
and dropped in one function does not need its phases separated.

When you knowingly keep two rates together, write the reason at the declaration. An undocumented mix is always
wrong, because the next reader cannot tell a deliberate choice from a type that simply accreted.

## Checklist

Before committing code, verify:

- [ ] No type mixes startup-fixed values, process-lifetime handles, and per-request or per-range state
- [ ] No field is `Option` only because it is absent outside one phase
- [ ] Nothing is locked because a minority of its fields mutate
- [ ] Facts that are constant for a run are resolved once at its start and carried as values
- [ ] No loop re-derives a value that cannot legitimately change while the loop runs
- [ ] Rules that change per release are not edited inside code that decodes, parses, or persists
- [ ] Values with different sources (build time, deploy time, runtime) have different homes
- [ ] Any deliberate mixing of rates carries a comment saying why

## References

- [principle-single-responsibility](principle-single-responsibility.md) - Related: Two rates of change are two
  reasons to change, which is the same split arrived at from the other side
- [principle-dry-wet](principle-dry-wet.md) - Related: Two copies that change on different schedules are two
  facts, however alike they look
- [principle-symmetry](principle-symmetry.md) - Related: Divergence on different schedules is when to break a
  symmetric pair on purpose
- [principle-type-driven-design](principle-type-driven-design.md) - Related: A per-phase type removes the
  `Option` fields that a mixed lifetime forces
- [principle-information-hiding](principle-information-hiding.md) - Related: Splitting by rate is what lets
  the volatile half change without widening the stable half's surface

## External References

- [Rate of Change, in Kent Beck's Implementation Patterns](https://zxuanhong.medium.com/kent-beck-implementation-pattern-principles-6-rate-of-change-4c63354cc84)
- [Tune Software Development for Rate of Change — Kent Beck](https://medium.com/@kentbeck_7670/tune-software-development-for-rate-of-change-not-rate-of-progress-56f93c15a769)
- [Shearing layers](https://en.wikipedia.org/wiki/Shearing_layers)
- [On the Criteria To Be Used in Decomposing Systems into Modules — Parnas](https://dl.acm.org/doi/10.1145/361598.361623)
