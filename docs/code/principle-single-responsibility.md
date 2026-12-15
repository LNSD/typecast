---
name: "principle-single-responsibility"
description: "Single Responsibility — one struct, one reason to change; split when it spans external systems or mixes I/O with pure computation. Load when designing structs, splitting modules, or reviewing types that do both"
type: "principle"
scope: "global"
---

# Single Responsibility Principle (SRP)

## Rule

A struct or module owns one responsibility. Split when any of these observable signals is present:

1. **Multiple external systems**: the methods touch several distinct outside worlds (Postgres, object storage,
   an RPC endpoint, the filesystem). Each boundary is its own concern. Three is a strong signal; two warrants a
   split when they change independently.
2. **Disjoint field access**: the methods partition into groups that touch non-overlapping sets of fields. The
   groups are separate types sharing a struct by coincidence.
3. **Mixed I/O and transformation**: the same unit both performs effects (query, fetch, write) and does pure
   computation (parsing, planning, encoding). Extract the pure part — it is the part worth unit testing, and
   effects make that impossible.

When a signal fires, split into focused units and compose them.

## Examples

1. **One concern per module in a crate**
   A provider crate is four modules, each with exactly one job: a registry (which endpoint serves which network,
   is it configured), a client (one endpoint, one connection, requests), a pool (one client per endpoint, started
   lazily, shut down together), and the trait impl that exposes the pool to the extraction pipeline.

```rust
// ❌ Bad — one struct owns the registry, the connections, the decoding, and the trait surface.
// Signals 1 and 2 both fire: it touches HTTP + the metadata store + the pipeline trait, and
// `endpoints`/`configured` are never read by the same methods that read `channels`/`in_flight`.
pub struct ProviderService {
    endpoints: Vec<EndpointSpec>,
    configured: HashMap<Network, bool>,
    channels: HashMap<Network, Channel>,
    in_flight: HashMap<Network, usize>,
}

impl ProviderService {
    pub fn is_configured(&self, network: Network) -> bool {}
    pub fn spec_for(&self, network: Network) -> Option<&EndpointSpec> {}
    pub async fn connect(&mut self, spec: &EndpointSpec) -> Result<Channel, ConnectError> {}
    pub async fn blocks(&self, range: BlockRange) -> Result<Vec<Block>, FetchError> {}
    pub fn decode(&self, raw: &[u8]) -> Result<Block, DecodeError> {}
    pub async fn shutdown(&mut self) {}
}
```

```rust
// ✅ Good — four units, each describable in one sentence, composed by the caller.
// The registry module — "which endpoint serves this network, and is it configured"
pub fn endpoint_for(network: Network) -> Option<EndpointSpec>;
pub fn is_configured(spec: &EndpointSpec) -> bool;

// The client module — "one endpoint, one connection"
pub struct BlockClient { /* ... */ }

impl BlockClient {
    pub async fn connect(spec: &EndpointSpec) -> Result<Self, ConnectError>;
    pub async fn blocks(&self, range: BlockRange) -> Result<Vec<Block>, FetchError>;
}

// The pool module — "one client per endpoint, lazily connected, shut down together"
pub struct ClientPool { /* ... */ }

impl ClientPool {
    pub async fn lease_for(&self, network: Network) -> Result<Lease, LeaseError>;
    pub async fn shutdown(self);
}

// The provider module — "expose the pool to the extraction pipeline"
pub struct PoolProvider { pool: ClientPool }
```

2. **Separate the pure transformation from the effect**
   Committing a batch splits in two: one function does the object-store I/O, another is a pure planning
   function. Only the pure one holds the tricky invariant (segments are cut on block-group boundaries, never
   mid-group), and only the pure one can be unit tested directly.

```rust
// ❌ Bad — the segmentation rule is trapped inside the I/O. Testing "a segment never
// starts mid-group" now requires a live object store, and the first version of this
// cut a segment at a node offset instead of a group boundary — decode stranded every
// entry after the seam, and no test could have caught it.
pub async fn commit_batch(store: &Store, rows: Vec<Row>) -> Result<Vec<SegmentId>, CommitError> {
    let mut committed = Vec::new();
    let mut current = Vec::new();
    for row in rows {
        if current.len() >= TARGET_ROWS && row.starts_group() {
            let id = store.put(encode(&current)).await?;
            committed.push(id);
            current.clear();
        }
        current.push(row);
    }
    if !current.is_empty() {
        committed.push(store.put(encode(&current)).await?);
    }
    Ok(committed)
}
```

```rust
// ✅ Good — the effect is a thin shell over a pure core.
/// Cut `rows` into segments on block-group boundaries.
///
/// A segment never starts mid-group: decode reads a group as a unit.
pub fn plan_segments(rows: &[Row], target_rows: usize) -> Vec<Range<usize>> {
    // pure: slice in, ranges out — tested with a slice, no object store
}

/// Encode and upload each planned segment. Returns the committed ids.
pub async fn commit_batch(store: &Store, rows: Vec<Row>) -> Result<Vec<SegmentId>, CommitError> {
    let mut committed = Vec::new();
    for range in plan_segments(&rows, TARGET_ROWS) {
        committed.push(store.put(encode(&rows[range])).await?);
    }
    Ok(committed)
}
```

## Why It Matters

A type with one responsibility has one reason to change. A pool changing its connection strategy cannot break
block decoding, because it does not contain any. A registry gaining a network cannot break the connect
handshake.

The testability consequence is concrete: anything fused to an effect can only be exercised by an integration or
e2e test, and those need Postgres, an object store, and a live endpoint — so they run in CI, not in the edit
loop, and the cases that are awkward to set up end up untested. Separable pure logic is tested with a slice and
an assertion, in milliseconds, at the point of the change.

## Pragmatism Caveat

Small structs that touch two systems are not automatically wrong. A writer that owns both an in-memory buffer
and the uploader is one concern, because the whole point of the type is the coupling between them (never block
the producer, flush in the background) — splitting them would put the invariant in neither half. A extractor owns
its connection pool because the pool's lifetime _is_ the extractor's lifetime.

When a signal fires and you keep the concerns together, say why in the module `//!` docs or a comment
(transactional atomicity, a shared invariant, a lifetime that cannot be split). An undocumented violation is
always wrong.

## Checklist

Before committing code, verify:

- [ ] Each struct or module can be described in one sentence without "and"
- [ ] No type both performs I/O and holds a non-trivial pure algorithm — the algorithm is a free function
- [ ] Fields partition into one cohesive group, not two groups touched by disjoint method sets
- [ ] A change to one concern (registry data, event mapping, lifecycle) touches one module
- [ ] Deliberate co-location of concerns is explained in the module docs

## References

- [principle-law-of-demeter](principle-law-of-demeter.md) - Related: Overloaded types are the ones callers end
  up navigating through
- [principle-open-closed](principle-open-closed.md) - Related: Extension points require variants that each own
  one concern
- [principle-inversion-of-control](principle-inversion-of-control.md) - Related: Separating pure logic is what
  makes injecting collaborators worthwhile
- [principle-dry-wet](principle-dry-wet.md) - Related: An abstraction serving two responsibilities is the wrong
  abstraction
- [principle-rate-of-change](principle-rate-of-change.md) - Related: Two rates of change are two reasons to
  change; the same split reached from the other side

## External References

- [SOLID: The Single Responsibility Principle (Uncle Bob)](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)
- [Single Responsibility Principle with a Rust Example](https://medium.com/@dogabudak/single-responsibility-principle-with-a-rust-example-2940504e3ebd)
