---
name: "principle-open-closed"
description: "Open/Closed — add behaviour by adding a registry entry or a trait impl, not by editing logic that already works. Load when adding variants, extending behaviour across crates, or reviewing match chains"
type: "principle"
scope: "global"
---

# Open/Closed Principle (OCP)

## Rule

Software entities should be open for extension and resistant to modification of established behavior. Add new
behavior by adding an entry to a registry, a new type implementing an existing trait, or a new value handed to
a composition root — not by editing logic that already works.

Introduce an extension point when any of these signals fires:

1. **Cross-crate extension**: behavior is added by another crate. A provider crate contributes to the pipeline
   without the pipeline crate knowing it exists — it hands over a value implementing a trait the pipeline
   declares.
2. **Externally growing variant space**: the variants track something outside the repo (networks, providers,
   node implementations, wire formats). New variants must be additive.
3. **Repeated branching sites**: the same `match` or `if` over the same variant set appears in more than one
   place. Consolidate it behind one lookup.

When none of these fire — the variant set is fixed by a spec, matched in one place, and local to a crate — a
plain `match` is the clearer choice.

## Examples

1. **Registry entry over a branching chain**
   Which endpoint serves which network is an externally growing variant space. Model it as a table of specs
   plus one lookup, with per-variant behavior carried in the entry.

```rust
// ❌ Bad — every new network edits three proven functions, and the three can drift out of sync.
// The version that shipped had a network in `endpoint_for` that `retry_budget_for` had never
// heard of, so it silently got the default budget and hammered a rate-limited endpoint.
pub fn endpoint_for(network: Network) -> Option<&'static str> {
    match network {
        Network::Mainnet => Some("https://mainnet.example"),
        Network::Testnet => Some("https://testnet.example"),
        _ => None,
    }
}

pub fn retry_budget_for(network: Network) -> u32 {
    match network {
        Network::Mainnet => 8,
        _ => 3, // a new network with a different budget means editing this too
    }
}

pub fn segment_path(network: Network, table: &str, seq: u64) -> String {
    match network {
        Network::Mainnet => format!("{table}/part-{seq:010}.parquet"),
        // ...and again here, in the one function every table in the system goes through
    }
}
```

```rust
// ✅ Good — one spec per network, behavior included; adding a network is a new table entry,
// and no existing code is touched.
pub struct NetworkSpec {
    pub network: Network,
    pub endpoint: &'static str,
    pub retry_budget: u32,
    /// Builds the object-store path for one segment of this network's tables.
    pub segment_path: fn(table: &str, seq: u64) -> String,
}

pub const NETWORKS: &[NetworkSpec] = &[
    NetworkSpec {
        network: Network::Mainnet,
        endpoint: "https://mainnet.example",
        retry_budget: 8,
        segment_path: |table, seq| format!("{table}/part-{seq:010}.parquet"),
    },
    // ...testnet, devnet
];

pub fn spec_for(network: Network) -> Option<&'static NetworkSpec> {
    NETWORKS.iter().find(|spec| spec.network == network)
}
```

2. **Trait objects as the cross-crate seam**
   The pipeline's provider surface is open: the pipeline crate declares a trait, and every provider crate
   supplies an implementation. The pipeline never learns what the providers are.

```rust
// ❌ Bad — the pipeline imports every provider crate and hardcodes the set.
// The pipeline crate now depends on each of them, adding a provider edits the pipeline,
// and the dependency graph gains a cycle the moment a provider wants a pipeline type.
pub fn build_pipeline(config: &Config) -> Pipeline {
    let mut providers = vec![
        Box::new(chain_a::ChainAProvider::new(&config.chain_a)) as Box<dyn BlockSource>,
        Box::new(chain_b::ChainBProvider::new(&config.chain_b)),
    ];
    if config.testing {
        providers.push(Box::new(fake_source::FakeProvider::default()));
    }
    Pipeline::new(providers)
}
```

```rust
// ✅ Good — the pipeline declares the seam; the binary composes. Adding a provider adds a
// crate and one line at the composition root, not an edit to the pipeline.
pub trait BlockSource: Send + Sync {
    fn network(&self) -> Network;
    fn stream(&self, from: BlockNumber) -> BoxStream<'_, Result<Block, SourceError>>;
}

pub struct PipelineBuilder {
    sources: Vec<Arc<dyn BlockSource>>,
}

impl PipelineBuilder {
    pub fn with_source(mut self, source: Arc<dyn BlockSource>) -> Self {
        self.sources.push(source);
        self
    }
}
```

## Why It Matters

Editing working code to add a variant is how regressions get introduced: the mainnet path is tested, the
testnet path is tested, and the third `match` arm you added to both is the one that ships broken. A registry
entry cannot break the entries above it. A trait implementation cannot break the implementation next to it.

The three signals make this checkable instead of speculative. A network registry is open because the set of
chains keeps growing; a mapping onto a wire protocol's fixed status codes stays a closed `match`, because the
spec pins the variants and abstracting it would buy nothing.

## Pragmatism Caveat

Not every `match` deserves a registry. If the variant set is frozen by an external spec (protocol status codes,
a fixed set of column types), matched in one or two co-located places, and internal to a crate, a `match` is
clearer and cheaper than an indirection layer. An enum plus `match` also gives you exhaustiveness checking that
a registry table does not: the compiler will not tell you a table entry is missing.

When a signal fires and you still keep the branching, add a brief comment saying why (the spec pins the
variants; the match sites are three lines apart). An undocumented violation is always wrong.

## Checklist

Before committing code, verify:

- [ ] New networks, providers, formats, or backends are added as data entries or trait impls, not new branches
- [ ] Per-variant behavior lives in the variant's own entry (a function field or trait impl), not in a shared
      function's `match` arms
- [ ] Crates extend a pipeline by handing it a value implementing its trait; the pipeline crate does not import
      the extending crates
- [ ] The same variant set is not matched on in more than one module, unless the sites are co-located and
      the variant set is frozen by an external spec
- [ ] A retained `match` over a spec-frozen variant set is exhaustive and documented as intentionally closed

## References

- [principle-single-responsibility](principle-single-responsibility.md) - Related: Extension points work only
  when each variant owns one concern
- [principle-dry-wet](principle-dry-wet.md) - Related: Extension points are the right home for genuinely shared
  behavior; flags on a shared helper are not
- [principle-least-surprise](principle-least-surprise.md) - Related: Registry entries must satisfy the same
  behavioral contract callers already expect

## External References

- [Understanding the Open/Closed Principle](https://dev.to/dazevedo/understanding-the-openclosed-principle-ocp-from-solid-keep-code-flexible-yet-stable-jo7)
