---
name: "rust-nonzero"
description: "NonZero integer types for values where zero is not representable: config limits, counts, sizes; compile-time-checked constants via const-evaluated expect. Load when declaring a numeric limit, count, or size, or reviewing one typed as a plain integer"
type: "core"
scope: "global"
---

# Non-Zero Integers (`std::num::NonZero`)

**A quantity for which zero is not a value is typed `NonZero*`, not a plain integer.** The plain integer
admits a state the domain has no meaning for, and every consumer either re-checks it or inherits a
divide-by-zero, an empty batch, or a semaphore that admits nobody. The `NonZero` type carries the proof once,
at construction, and the compiler enforces it everywhere the value flows.

Validation of externally supplied values is owned by
[principle-validate-at-edge](principle-validate-at-edge.md); `*_unchecked` constructors and their
`// SAFETY:` discipline are owned by [rust-fn-unchecked](rust-fn-unchecked.md). This document is about when a
value is a `NonZero` type and how its constants are written.

## 1. Type the Domain, Not the Wire

A concurrency limit, a batch size, a retry cap, a rate limit, a chunk length — any value whose zero has no
meaning, or whose zero means "the feature is off" rather than "zero of the thing" — is declared as the
matching `NonZero*` type at the point it enters the type system, config structs included. Deserialization then
rejects zero for free: serde's `NonZero*` impls fail on `0`, so the operator's typo surfaces as a parse error
at the boundary that let it in ([principle-validate-at-edge](principle-validate-at-edge.md)), not as a stalled
worker holding a zero-permit semaphore.

"Zero means disabled" is spelled `Option<NonZero*>`, which says it in the type: `None` is disabled, `Some` is
a limit that is actually a limit. The niche guarantees `Option<NonZeroU32>` is the same size as `u32`, so the
honest type costs nothing.

```rust
// ❌ Bad — zero is representable but meaningless, so the check lands on every consumer.
// The one consumer that forgot shipped a fetcher that spins on an empty page forever.
pub struct FetchConfig {
    /// Number of blocks fetched per request. `0` disables fetching.
    pub blocks_per_request: u32,
}
```

```rust
// ✅ Good — zero is unrepresentable, and "disabled" is a state the type spells out.
pub struct FetchConfig {
    /// Number of blocks fetched per request.
    pub blocks_per_request: NonZeroU32,
    /// Maximum requests per minute. `None` means unlimited.
    pub rate_limit_per_minute: Option<NonZeroU32>,
}
```

## 2. Constants Are Const-Evaluated, So a Bad Literal Fails the Build

A `NonZero*` constant is written `NonZero*::new(N).expect("...")`. A `const` item is evaluated at compile
time, so a zero literal is a compile error at the declaration, with the `expect` message as the diagnostic —
the bad value never reaches a running process. The `expect` message states what the value is, so the build
error reads as a sentence.

```rust
// ✅ Good — a typo'd `0` here is a compile error, not a runtime panic in whichever
// service happens to construct the client first.
const DEFAULT_CONCURRENT_REQUEST_LIMIT: NonZeroU16 =
    NonZeroU16::new(1024).expect("1024 is a non-zero request limit");
```

The same guarantee is available in expression position through an inline `const` block. The canonical site is
a serde default fn: the literal lives in a fn body, so without the block the `expect` is a runtime panic that
fires the first time a config omits the field.

```rust
// ❌ Bad — evaluated at runtime, so a typo'd `0` panics inside deserialization of the
// first config that leaves the field out, long after the build that introduced it.
fn default_blocks_per_request() -> NonZeroU32 {
    NonZeroU32::new(100).expect("100 is a non-zero page size")
}
```

```rust
// ✅ Good — the block forces compile-time evaluation, so the default is checked at
// build time exactly like a named constant.
fn default_blocks_per_request() -> NonZeroU32 {
    const { NonZeroU32::new(100).expect("100 is a non-zero page size") }
}
```

A named `const` item is the default form; the inline block is for a literal used in exactly one place. A
value used twice is a named constant.

## 3. Const Evaluation Replaces `new_unchecked` for Literals

`NonZero*::new_unchecked` is never called on a literal. It is `unsafe`, it carries the call-site obligations
of [rust-fn-unchecked](rust-fn-unchecked.md), and it buys nothing: the const-evaluated `new(...).expect(...)`
form compiles to the same constant, checks the literal at build time, and leaves no obligation behind. An
`unsafe` block whose entire justification is "the literal is visibly not zero" is proof the author reached
for the wrong constructor.

```rust
// ❌ Bad — unsafe with nothing to buy. The next edit changes the literal, and the
// SAFETY comment silently stops being true.
// SAFETY: 8 is not zero.
const READ_AHEAD: NonZeroUsize = unsafe { NonZeroUsize::new_unchecked(8) };
```

```rust
// ✅ Good — the same constant, checked by the compiler instead of the reviewer.
const READ_AHEAD: NonZeroUsize = NonZeroUsize::new(8).expect("8 is a non-zero read-ahead depth");
```

When a `new_unchecked` on a runtime value is warranted, and what its declaration and call sites must carry,
is owned by [rust-fn-unchecked](rust-fn-unchecked.md).

## Checklist

Before committing code, verify:

- [ ] No config field, limit, count, or size for which zero is meaningless is typed as a plain integer
- [ ] No field uses a zero sentinel for "disabled" where `Option<NonZero*>` states it in the type
- [ ] Every `NonZero*` constant is built with `new(...).expect(...)` in const position, with a message naming
      the value
- [ ] No inline `const { ... }` block wraps a value used more than once; repeated values are named constants
- [ ] No `new_unchecked` call takes a literal argument

## References

- [principle-type-driven-design](principle-type-driven-design.md) - Foundation: The type carries the proof, so
  consumers stop re-checking it
- [principle-validate-at-edge](principle-validate-at-edge.md) - Foundation: Zero from a config file or request
  is rejected at the boundary that let it in
- [rust-fn-unchecked](rust-fn-unchecked.md) - Related: Owns the `# Safety` / `// SAFETY:` discipline that
  governs `new_unchecked` on runtime values
