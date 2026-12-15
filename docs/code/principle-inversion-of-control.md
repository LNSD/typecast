---
name: "principle-inversion-of-control"
description: "Inversion of Control — accept dependencies as parameters instead of constructing them. Load when designing components, wiring collaborators, or making code testable without external systems"
type: "principle"
scope: "global"
---

# Inversion of Control (Dependency Injection)

## Rule

A unit declares what it needs; it does not go and find it. Pass collaborators in — as function parameters, as
struct fields set by the constructor, or as generic parameters — instead of constructing them inside.

Inject when either signal fires:

1. **It performs I/O**: it opens a connection, reads or writes files, talks to Postgres or an object store, or
   reads the clock. Tests must be able to substitute it.
2. **It varies by context**: production and tests (or one deployment mode and another) need different
   instances.

If neither fires — a `Vec`, a `HashMap`, a pure helper in the same module — construct it inline. Injecting it
is noise.

Rust gives two shapes for the seam, and they are not interchangeable. A generic parameter (`S: Store`)
monomorphizes, keeps the call devirtualized, and is the default for a collaborator fixed at construction. A
trait object (`Arc<dyn Store>`) is for sets assembled at runtime or stored heterogeneously — the composition
root's registry of providers, not a struct's single collaborator.

## Examples

1. **Inject the effect, not the machinery that performs it**
   A renderer needs the current contents of a file to show what a write would change. It takes a reader.

```rust
// ❌ Bad — the filesystem call is baked in. To test "writing over an existing file renders a
// real diff", the test must create temp directories and real files; to test the new-file case
// it must guarantee a path does NOT exist. Neither test is about the filesystem.
pub fn diff_for(path: &Path, new_text: &str) -> Diff {
    let old_text = fs_err::read_to_string(path).ok();
    Diff { path: path.to_owned(), old_text, new_text: new_text.to_owned() }
}
```

```rust
// ✅ Good — the one effect is a parameter. Production passes the real reader; tests pass a
// closure and assert on pure data, in microseconds, with no temp directory.
pub fn diff_for(path: &Path, new_text: &str, read: impl Fn(&Path) -> Option<String>) -> Diff {
    Diff { path: path.to_owned(), old_text: read(path), new_text: new_text.to_owned() }
}

pub fn read_from_disk(path: &Path) -> Option<String> {
    fs_err::read_to_string(path).ok()
}

// The test — no framework, just a closure:
let existing = |path: &Path| (path == Path::new("/data/a.txt")).then(|| "old".to_owned());
assert_eq!(diff_for(Path::new("/data/a.txt"), "new", existing).old_text.as_deref(), Some("old"));
```

2. **Take the ambient value; do not reach for it**
   The clock, the environment, and the working directory are inputs. Read them at the entrypoint and pass them
   down.

```rust
// ❌ Bad — `Instant::now` and the env var are read deep in the call graph. Testing "the backoff
// gives up after the deadline" now requires the test to actually sleep, so it either takes
// thirty seconds or is written to sleep one millisecond and is flaky on a loaded CI box.
pub async fn fetch_with_backoff(client: &BlockClient, range: BlockRange) -> Result<Vec<Block>, FetchError> {
    let deadline = Instant::now() + Duration::from_secs(30);
    let budget: u32 = std::env::var("RETRY_BUDGET").ok().and_then(|v| v.parse().ok()).unwrap_or(3);
    // ...
}
```

```rust
// ✅ Good — the policy and the clock arrive as arguments; the entrypoint reads the environment once.
pub struct RetryPolicy {
    pub budget: u32,
    pub deadline: Instant,
}

pub async fn fetch_with_backoff(
    client: &BlockClient,
    range: BlockRange,
    policy: RetryPolicy,
    now: impl Fn() -> Instant,
) -> Result<Vec<Block>, FetchError> {
    // tests drive `now` forward by hand and assert the give-up behavior without sleeping
}
```

## Why It Matters

Without injection, a unit's dependencies are invisible: nothing in `diff_for(path, new_text)` says it touches
the disk. With injection, the signature _is_ the dependency list, and a reviewer sees a function's whole blast
radius without reading its body.

It is also the only seam Rust gives you. There is no runtime patching here: a `reqwest::Client::new()` inside a
function body cannot be replaced by a test, at any price. Either the collaborator is in the signature or the
code is reachable only through an integration test — and integration tests need Postgres and an object store,
so they run in CI rather than in the edit loop, and the awkward cases end up uncovered.

Injection is what keeps the dependency graph acyclic, too: the pipeline crate never depends on the provider
crates, because implementations arrive as values the binary composes and passes in.

## Pragmatism Caveat

Do not inject for the sake of it. A extractor may construct its own connection pool from the URL in its config:
the pool's lifetime is the extractor's lifetime, no other implementation exists, and the integration test injects
a real throwaway database URL instead — the seam is the URL, not the pool. Injecting the value one level up (a
URL, an endpoint spec, a path) is very often better than injecting the object.

Do not reach for `Arc<dyn Trait>` where a generic parameter fits, and do not introduce a trait with exactly one
implementation and no test double: that is indirection bought with nothing.

When an I/O dependency is deliberately constructed inside, the seam that replaces it must exist and be named in
a comment. An I/O dependency with no seam at all is always wrong, and so is an undocumented violation.

## Checklist

Before committing code, verify:

- [ ] Every I/O collaborator is a parameter, a constructor argument, or a generic parameter — not constructed
      inline
- [ ] Effects a test needs to control are parameters (a reader closure, a clock, a spec), with the real
      implementation supplied by the caller
- [ ] `std::env`, the current directory, and the clock are read at entrypoints and passed down, not read deep in
      the call graph
- [ ] The unit can be exercised with a hand-written fake or a local fixture, without Postgres or an object store
- [ ] Generic parameters are used for fixed collaborators; trait objects only where the set is runtime-assembled
- [ ] Where a dependency is constructed internally, the injectable seam (URL, spec, path) is documented
- [ ] No trait exists solely to wrap a single implementation that nothing substitutes

## References

- [principle-law-of-demeter](principle-law-of-demeter.md) - Related: Injecting the exact value needed removes
  the reason to navigate an object graph
- [principle-single-responsibility](principle-single-responsibility.md) - Related: A unit with one responsibility
  has few enough collaborators to inject them all
- [principle-open-closed](principle-open-closed.md) - Related: The injection seam and the extension point are
  the same trait

## External References

- [Inversion of Control (Kent C. Dodds)](https://kentcdodds.com/blog/inversion-of-control)
- [Inversion of Control Containers and the Dependency Injection pattern (Martin Fowler)](https://martinfowler.com/articles/injection.html)
- [Beginner's Guide to Inversion of Control (HackerNoon)](https://hackernoon.com/beginners-guide-to-inversion-of-control)
