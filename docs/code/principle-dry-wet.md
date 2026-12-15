---
name: "principle-dry-wet"
description: "DRY vs WET — deduplicate knowledge, tolerate coincidental similarity. Load when extracting shared helpers, creating abstractions, or reviewing duplicated-looking code"
type: "principle"
scope: "global"
---

# DRY/WET Balance (Don't Repeat Yourself vs. Write Everything Twice)

## Rule

Every piece of **knowledge** — a formula, a wire format, a storage layout, a policy — has exactly one
authoritative representation. Deduplicate knowledge. Do **not** deduplicate code that merely looks alike but
belongs to independent concerns that will diverge.

Before extracting a shared helper, apply these checks:

1. **Same knowledge, not same shape**: does the duplication encode the same fact? A table's object-store
   layout is one fact about the namespace. Two row-mapping loops targeting _different execution models_ are
   two facts that happen to look alike.
2. **Rule of Three**: resist extracting on the second occurrence. Wait for the third, when you can see which
   parts actually vary.
3. **Inline test for a wrong abstraction**: if the shared function has a parameter or conditional whose only
   job is to pick a caller's behavior, the abstraction is wrong. Inline it back and let each caller evolve.
4. **Serialized-boundary test**: where the two copies sit on opposite sides of a boundary the value is
   serialized across, the shared fact is the **encoding**, not the type. What each side must keep correct is
   the bytes it writes or accepts — a shared struct checks field names, and field names are not what breaks.
   Each side implements only the direction it performs: a writer converts into the stored
   form, a reader out of it. The inverse impl written for symmetry is dead code that still has to be kept
   correct, and it invites a caller to convert in a direction its side has no business performing.

   **The seam belongs to the layer above, beside the type it produces.** The crate that owns the core type
   never learns that a consumer exists, so the conversion is declared in the consuming crate, in the same
   module as the local type — the reader finds the type and the one seam that produces it in one place, and
   coherence keeps it there for free. A conversion pushed down into the core crate inverts the dependency and
   widens that crate's charter by exactly the concept it was keeping out.

   A seam converting between two already-valid values re-derives nothing: where the source type's invariant is
   at least as strong as the target's, it builds the target through an unchecked constructor rather than
   parsing a value that was parsed upstream. Re-validating is a second copy of the check, and the copy is the
   one that will disagree.

**Size the honest copy before deciding.** Write out the version each side actually needs. If one of them
carries none of the behavior — fields, serde derives, and nothing else — the two sides shared a shape, not
knowledge, and a shape does not earn a dependency edge.

**Duplication is far cheaper than the wrong abstraction.** Inlining a premature abstraction is progress.

When the duplication _is_ one fact but no existing crate can own it, the answer is a **new crate that can** —
not a re-export chain, and not hoisting the fact into whichever crate everything already depends on. That
crate is legitimate when it owns the concept by charter, holds no concrete type belonging to a caller, and
drags no dependency in behind it.

## Examples

1. **Same knowledge — one authoritative representation**
   A segment's object-store layout is a fact about the storage namespace; the writer, the catalog, and the CLI
   all need it.

```rust
// ❌ Bad — the layout convention is re-derived in three crates. Adding a revision component
// to the prefix means finding every format string, and missing one leaves the CLI listing
// an empty directory while the writer happily fills a different one.
let key = format!("tables/{table}/part-{seq:010}.parquet");
// ...and again where the catalog registers the segment
let path = format!("tables/{}/part-{:010}.parquet", meta.table, meta.seq);
// ...and again where the CLI prints where the data went
println!("wrote tables/{table}/part-{seq:010}.parquet");
```

```rust
// ✅ Good — one module owns the fact; everything else asks for it. Adding a revision
// component becomes a one-line change instead of a search.
/// Object-store key for a table segment.
pub fn segment_key(table: &TableName, seq: u64) -> String {
    format!("tables/{table}/part-{seq:010}.parquet")
}
```

2. **Coincidental similarity — keep them separate**
   Two sets of column names, structurally identical, encoding different knowledge.

```rust
// ❌ Bad — one shared set, because "they're both lists of special column names".
// Now hiding a new bookkeeping column from query output silently makes it
// un-declarable in a schema, and reserving a name silently hides it from results.
pub const SPECIAL_COLUMNS: &[&str] = &["_block_number", "_block_hash", "_ingested_at", "_row_id"];
```

```rust
// ✅ Good — two facts, two homes, free to diverge. Neither set can be edited
// into changing the other's behavior, because neither set is the other's.
/// A NAMESPACE fact: names a schema may not declare; the loader rejects them.
const RESERVED_COLUMNS: &[&str] = &["_block_number", "_block_hash", "_ingested_at", "_row_id"];

/// A PROJECTION policy: bookkeeping columns omitted from `select *` results.
const HIDDEN_COLUMNS: &[&str] = &["_ingested_at", "_row_id"];
```

3. **Wrong abstraction — inline it back**
   One mapper turns decoded rows into a **batch** result, another into a **streaming** microbatch. They look
   almost identical. They are not the same knowledge.

```rust
// ❌ Bad — one "universal" mapper with a mode flag. The two paths already differ (streaming
// carries a watermark and must emit retractions on rollback; batch has neither, and must emit
// nothing for an empty range rather than an empty microbatch). Every execution-model change
// adds another flag, and each flag is a chance to break the other caller.
fn map_rows(
    rows: &[Row],
    mode: Mode,
    options: MapOptions, // { emit_watermark, allow_retractions, empty_as_none }
) -> Vec<RecordBatch> {
    // ~80 lines of `if mode == Mode::Streaming { ... } else { ... }`
}
```

```rust
// ✅ Good — two mappers, each owning one execution model's rules, each independently testable.
// A change to streaming semantics cannot reach the batch mapper's tests.
/// Map decoded rows to a batch result. An empty range produces no batches.
pub fn to_batches(rows: &[Row]) -> Vec<RecordBatch> {
    // ...
}

/// Map decoded rows to a streaming microbatch, carrying the watermark and any retractions
/// implied by a rollback at the range boundary.
pub fn to_microbatch(rows: &[Row], watermark: BlockNumber) -> Microbatch {
    // ...
}
```

4. **Across a serialized boundary — share the encoding, not the type**
   One service writes a resume position, another reads it back. The two look like one struct, but what
   couples them is the bytes.

```rust
// ❌ Bad — the writer and the reader are pinned to one struct, which makes the wire format look like
// the compiler's problem. Renaming a field compiles on both sides and silently stops reading
// anything already written; a staged rollout, where readers ship a week before writers, ships two
// incompatible readings at once.
pub struct SyncPosition {
    pub network: NetworkId,
    pub block: BlockNum,
}
```

```rust
// ✅ Good — the writing crate declares the shape it stores and the seam that produces it, together
// in one module. The conversion sits above the core type and beside the local one, so the crate
// owning `SyncPosition` never learns a stored form exists. Only the direction this crate performs is
// written: it never reads a position back, so the inverse belongs beside the reader's own type, in
// the crate that reads, when that crate exists.
pub struct StoredPosition {
    network: StoredNetwork,
    block: u64,
}

impl From<SyncPosition> for StoredPosition {
    fn from(position: SyncPosition) -> Self {
        // SAFETY: `NetworkId` accepts a narrower set of names than `StoredNetwork` does, so the
        // value is already valid here and re-parsing it could only fail on a network that cannot
        // exist.
        let network = StoredNetwork::from_owned_unchecked(position.network.into_inner());
        Self { network, block: position.block.get() }
    }
}
```

## Why It Matters

Duplicated knowledge means coordinated edits. Miss one copy of a storage-layout template and segments land
under a prefix nothing reads — silent data loss, with no compile error and no test failure.

Duplicated _shape_ forced into one abstraction costs more. A shared `map_rows(rows, mode, options)` couples
one execution model to the other: a change on one side touches code the other side's tests cover, and the
flags grow until nobody can say what the function does without reading every branch. Undoing that is harder
than never building it.

A type shared across a service boundary costs a third way: it asserts that both sides deploy together. Where
they do not — and a staged rollout says they do not — the compiler's approval is worth nothing, because the
skew is in the bytes and the type system never looked at them. Two types are honest about that skew and leave
each side free to handle it; one shared type hides it until production.

## Pragmatism Caveat

The Rule of Three is a heuristic. Two occurrences of an unmistakable fact (a wire-format constant, a magic
number from a spec) can be extracted immediately; three occurrences that serve three execution models should
stay apart.

Small helpers duplicated across module or crate boundaries are usually correct. A four-line conversion helper
copied into two sibling modules is not a violation: promoting it to `pub(crate)` or to a shared crate to save
eight lines widens an API surface and stops the two modules changing independently. Prefer the private copy.

When you keep duplication on purpose, say so in a comment. When you extract, make sure the name describes the
shared _concept_ (`segment_key`), not the shared _shape_ (`map_rows`, `handle_thing`). An undocumented
decision either way is always wrong.

## Checklist

Before committing code, verify:

- [ ] Extracted code encodes one fact, not one syntax shape
- [ ] No shared helper takes a flag, mode, or `kind` parameter that exists only to select a caller's behavior
- [ ] Wire-format constants, storage layouts, and spec values have exactly one definition
- [ ] Similar-looking code that serves two execution models or two policies stays in two places
- [ ] Deliberate duplication carries a comment explaining that the similarity is coincidental
- [ ] Cross-crate hoisting is justified by shared knowledge, not by line count
- [ ] A value exchanged across a service boundary couples the two sides through its encoding, not through one
      struct both sides depend on
- [ ] Each side of a boundary implements only the conversion direction it performs; no inverse impl exists
      for symmetry alone
- [ ] The local copy each side would need was written out before centralizing was chosen
- [ ] A genuinely shared fact that no crate owns got a new crate, not a home in whichever crate everything
      already depends on

## References

- [principle-single-responsibility](principle-single-responsibility.md) - Related: A helper serving two concerns
  is the wrong abstraction by definition
- [principle-open-closed](principle-open-closed.md) - Related: Registries and extension points are where
  genuinely shared behavior belongs; flags are not
- [principle-least-surprise](principle-least-surprise.md) - Related: An abstraction named for its shape rather
  than its concept surprises every caller
- [principle-symmetry](principle-symmetry.md) - Related: Make near-duplicates symmetric first; only then is it
  visible whether they are one fact or two
- [principle-rate-of-change](principle-rate-of-change.md) - Related: Two copies that change on different
  schedules are two facts, whatever their shape says

## External References

- [The Wrong Abstraction — Sandi Metz](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)
- [DRY is about Knowledge (Verraes)](https://verraes.net/2014/08/dry-is-about-knowledge/)
- [Caught in a Bad Abstraction — Israeli Tech Radar](https://medium.com/israeli-tech-radar/caught-in-a-bad-abstraction-55bfe6634b83)
- [DRY: Most Over-rated Programming Principle — Gordon C](https://gordonc.bearblog.dev/dry-most-over-rated-programming-principle/)
