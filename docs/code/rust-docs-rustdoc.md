---
name: "rust-docs-rustdoc"
description: "Rustdoc: crate, module and item levels; mandatory # Panics and # Errors; never # Returns, # Arguments or # Examples. Load when writing a /// or //! block"
type: "core"
scope: "global"
---

# Rustdoc

Rustdoc is the consumer's channel ([rust-docs](rust-docs.md)): the hover text at every call site and the
rendered API page. It carries contracts and domain, in the timeless present. History, process, and the
argument for an exception belong in a `//` comment ([rust-docs-comments](rust-docs-comments.md)).

## 1. Three Levels, Three Questions

Each level answers a different question, and a block that answers the wrong one is in the wrong place.

| Level      | Written as            | Answers                                                        |
|------------|-----------------------|----------------------------------------------------------------|
| **Crate**  | `//!` in `src/lib.rs` | What is this crate for, and why would I depend on it?          |
| **Module** | `//!` at the top of a module | Why does this module exist, and what does it defend against? |
| **Item**   | `///` on the item     | What does calling this give me, and what must I uphold?        |

```rust
// ✅ Good — the crate root, in the terms of someone deciding whether to depend on it.
//! Block extraction for append-only ledgers.
//!
//! Turns an endpoint and a block range into decoded rows, in ascending block
//! order, with rollbacks reconciled before they reach a consumer.

// ✅ Good — the module says why it exists and what it protects, which is the fact
// the next editor most needs and no signature carries.
//! Segment planning: where a batch of rows is cut into files.
//!
//! Segments are cut on block-group boundaries only. Decode reads a group as a
//! unit, so a seam inside one strands every entry after it.
```

A module `//!` block is where an invariant that the module relies on, or upholds, is stated. That is a fact
about this code, so it belongs here rather than in a code rule: the reader who needs it is editing this
file.

## 2. Say the Contract, Briefly

Every public item carries a description: one or two sentences, contract first. Non-obvious behavior — edge
cases, ordering, atomicity — earns another sentence. Nothing else does.

```rust
// ❌ Bad — a paragraph per parameter, restating the signature in prose. It says
// nothing a reader cannot see, and it goes stale the moment an argument moves.
/// Inserts a record into the database
///
/// # Arguments
/// * `pool` - The database connection pool used for executing the insert
/// * `record` - The record data structure containing all fields to be inserted
pub async fn insert(pool: &Pool, record: Record) -> Result<(), Error> {}

// ✅ Good — the contract, then the one behavior a caller has to schedule around.
/// Insert every record in a single transaction. All-or-nothing.
pub async fn insert_batch(pool: &Pool, records: Vec<Record>) -> Result<(), Error> {}
```

`# Arguments` is never written. A parameter that needs explaining needs a better name or a type that carries
the meaning ([pattern-newtype](pattern-newtype.md)).

## 3. Sections That Are Never Written

- **`# Returns`** — the return type says it. A sentence restating `-> Config` as "returns the current
  configuration" is noise that survives until the signature changes and then becomes wrong.
- **`# Arguments`** — see above.
- **`# Examples`** — usage examples are what tests are for, and a hand-written example compiles only until it
  doesn't. The exception is a doctest that **pins a contract**: [rust-fmt](rust-fmt.md) requires one on every
  formatting impl, because the exact rendering is the promise and an assertion is the only form of it that
  cannot drift. A doctest asserting a contract is required; one demonstrating typical usage is not written.

Every one of those bans rests on the same premise: the reader is holding the signature. The return type is
visible, the parameter names are visible, and a section restating them adds a second place for the same fact
to rot.

**Where the reader has no signature, the premise fails and the sections come back.** An item whose rustdoc is
**product surface** — read by someone invoking it through the application rather than calling it from Rust —
has a reader with no types to consult and no parameter names to improve. A SQL function invoked as
`shift_units('1.5', 18)` from a query is the case this workspace has. There, `# Arguments` is the only place
a parameter's data type and meaning can live, and `# Returns` the only place a format transformation can.
Such items are governed by their own crate-scoped rule, which requires these sections and is right to.

The test is not "is this public" but **"can the reader see the signature?"** For ordinary Rust items the
answer is yes, and the bans stand.

```rust
// ❌ Bad — a usage demo, duplicating a test and rotting on the next signature change.
// `/// Validate a table name against the naming rules.` is the whole doc needed.
/// Validates a table name
///
/// # Examples
/// ```
/// assert!(validate_name("my_table").is_ok());
/// ```
pub fn validate_name(name: &str) -> Result<(), Error> {}
```

## 4. Sections That Are Mandatory

**`# Panics`** — any function that can panic says so, and names the condition. That includes a function whose
body reaches an `unwrap`, an `expect`, a `panic!`, an indexing operation on a data-derived index, or a call to
something that panics.

```rust
// ✅ Good — the condition, not the mechanism.
/// The highest block covered by `ranges`.
///
/// # Panics
///
/// Panics if `ranges` is empty.
pub fn max_block(ranges: &[BlockRange]) -> BlockNumber {}
```

The section documents a panic a caller can actually reach. An `unwrap` or `expect` that a code invariant makes
unreachable is the exception: it carries a `// SAFETY:` comment on its statement, stated where the call sits,
and gets **no** `# Panics` section — documenting a panic that cannot occur would mislead the caller. That
comment and the proof behind it are owned by [error-handling](error-handling.md).

**`# Errors`** — any fallible public function describes what its failures mean. The variants themselves are
documented on the error type, which [error-reporting](error-reporting.md) governs; this section
says which of them a caller can expect here, and what they imply.

**`# Safety`** — required on every constructor that skips validation. Those rules, including the `// SAFETY:`
comment each call site carries, are owned by [rust-fn-unchecked](rust-fn-unchecked.md).

Two adjacent requirements live elsewhere and are not restated here: the documentation template for error enums
and their variants ([error-reporting](error-reporting.md)), and the `Cargo.toml` feature comment
([cargo-manifest](cargo-manifest.md)).

## Checklist

Before committing code, verify:

- [ ] The crate root `//!` says what the crate is for, in the terms of someone deciding whether to depend on it
- [ ] Every module has a `//!` block saying why it exists and stating any invariant it relies on or upholds
- [ ] Every public item has a one-or-two-sentence description, contract first
- [ ] No `# Returns`, `# Arguments`, or usage-demo `# Examples` section was added
- [ ] Any doctest present pins a contract rather than demonstrating typical usage
- [ ] Every function that can panic has a `# Panics` section naming the condition
- [ ] A provably-unreachable `unwrap`/`expect` has a `// SAFETY:` comment on its statement and no `# Panics`
      section
- [ ] Every fallible public function has an `# Errors` section saying what its failures mean
- [ ] Every validation-skipping constructor has a `# Safety` section

## References

- [rust-docs](rust-docs.md) - Extends: The intent rule, the audience routing, and the shared voice, applied to
  the consumer's channel
- [rust-docs-comments](rust-docs-comments.md) - Related: The editor's channel, and the leading comment that
  sits after a doc comment
- [rust-fn-unchecked](rust-fn-unchecked.md) - Related: Owns `# Safety` sections and their call-site comments
- [error-handling](error-handling.md) - Related: Owns the `// SAFETY:` comment on a
  provably-unreachable unwrap/expect, which stands in for the omitted `# Panics` section
- [rust-fmt](rust-fmt.md) - Related: The one place a doctest is mandatory, because the rendering is the contract
- [error-reporting](error-reporting.md) - Related: Owns the error enum and variant documentation template
- [cargo-manifest](cargo-manifest.md) - Related: Owns `Cargo.toml` feature documentation
