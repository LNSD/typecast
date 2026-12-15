---
name: "pattern-newtype"
description: "Newtypes for identity, invariants, and units: private field, FromStr as the only validator. Load when a domain value is a bare String or integer, or two same-typed parameters sit side by side"
type: "core"
scope: "global"
---

# Newtype (Wrapped Primitive)

## Rule

A domain value carried as a bare `String` or integer makes every reader remember an invariant the compiler
could have remembered for them. When the value has an **identity**, an **invariant**, or a **unit**, declare it
as a newtype — `struct TableName(String)` — a primitive the compiler refuses to interchange with its
neighbours.

A value earns a newtype when it does at least one of three jobs:

1. **Identity** — same-typed values that must never be swapped: a table name, a table name, and the storage
   prefix derived from them meeting in one function.
2. **Invariant** — a constraint established once, at the edge, and never re-checked: a non-zero pool size, a
   lowercase-ASCII table name.
3. **Unit** — a unit, base, or convention a bare primitive cannot state: block versus slot number, inclusive last
   versus exclusive end, milliseconds versus seconds.

Three signals a newtype is missing, all visible in a diff:

- Two parameters of the same primitive type sit side by side (`commit(table: &str, table: &str)`).
- A `- 1` or `+ 1` whose meaning lives in a comment rather than in a type.
- A doc comment saying what the type should have said: _"must be lowercase"_, _"exclusive"_, _"in ms"_.

**Declaring.** A tuple struct with a **private** field, so construction cannot bypass the invariant. The
validating constructor is `FromStr` (or `TryFrom`) and nothing else — see
[rust-fn-unchecked](rust-fn-unchecked.md) for the narrow cases where a constructor may skip it. Add `Display`,
`AsRef<str>`, and `#[serde(try_from = "...")]`, so the type is as convenient as the primitive it replaces and
deserialization runs the same check.

**Constructing.** At the boundary the value enters through, and nowhere else. A newtype constructed all over
the domain is a newtype whose invariant nobody can locate.

## Examples

1. **Two names that are not the same name**
   A commit takes the table and the table it belongs to. Both are strings, they sit side by side, and
   transposing them produces a plausible-looking call that compiles.

```rust
// ❌ Bad — two bare strings in the same signature. `commit_segment(table, table)`
// compiles, writes a segment under a prefix that names a table that does not exist,
// and the only symptom is a query returning no rows for a table that was written.
pub async fn commit_segment(table: &str, table: &str, segment: &Segment) -> Result<(), CommitError> {}
```

```rust
// ✅ Good — two types, so the transposition is a compile error at every call site, forever.
pub struct TableName(String);
pub struct TableName(String);

pub async fn commit_segment(
    table: &TableName,
    table: &TableName,
    segment: &Segment,
) -> Result<(), CommitError> {}
```

2. **A base written into the type, and enforced at the edge**
   Ranges are half-open everywhere in the pipeline, but `u64` cannot say so, and the one caller that read it as
   inclusive processed one block twice on every batch boundary.

```rust
// ❌ Bad — the convention lives in a doc comment, and the `+ 1` that reconciles the two
// readings is copied to three call sites. The one that dropped it re-processed the
// boundary block on every batch, double-counting a day of transfers before anyone
// noticed the totals drift.
/// Scan blocks `first` through `last`, inclusive.
pub async fn scan(first: u64, last: u64) -> Result<Vec<Row>, ScanError> {}

let rows = scan(range.start, range.end - 1).await?;
```

```rust
// ✅ Good — the convention is the type, and the one conversion between the two lives in
// one function. A missing conversion is now a missing call, not an absent `+ 1`.
pub struct BlockNumber(u64);

/// A half-open block range: `first` included, `end` excluded.
pub struct BlockRange { first: BlockNumber, end: BlockNumber }

impl BlockRange {
    /// The last block in the range, for APIs that address blocks inclusively.
    pub fn last(&self) -> BlockNumber {
        BlockNumber(self.end.0 - 1)
    }
}

pub async fn scan(range: &BlockRange) -> Result<Vec<Row>, ScanError> {}
```

3. **Brand the subset a function actually requires**
   An endpoint is a URL, but not every URL is one this client can dial. When a _subset_ of a type is what a
   function requires, make the subset a type too, narrowed once where the value is parsed rather than
   re-checked defensively at each call.

```rust
// ❌ Bad — every caller is trusted to have checked the scheme, and the one that did not
// hands a `file://` URL from a config file straight to the connection builder, which
// fails at dial time with an error naming neither the config key nor the value.
pub async fn connect(endpoint: &Url) -> Result<Client, ConnectError> {
    Client::dial(endpoint).await
}
```

```rust
// ✅ Good — two types, because there are two claims: it is a URL, and it is one this
// client can dial. The narrowing happens once, where the value is parsed.
pub struct HttpUrl(Url);

impl TryFrom<Url> for HttpUrl {
    type Error = NotHttpUrl;

    fn try_from(url: Url) -> Result<Self, Self::Error> {
        match url.scheme() {
            "http" | "https" => Ok(Self(url)),
            scheme => Err(NotHttpUrl { scheme: scheme.to_owned() }),
        }
    }
}

// Cannot be called with a `file://` URL, so it needs no check and has no failure mode.
pub async fn connect(endpoint: &HttpUrl) -> Result<Client, ConnectError> {}
```

## Why It Matters

**The compiler remembers, so the reader does not.** "The first argument is the table"; "this range is
half-open"; "this string is a prefix, not a name" — each is a fact a maintainer holds in their head at every
call site, and forgets exactly once.

**API misuse becomes a compile error instead of a plausible result.** The failures a newtype prevents are the
quiet ones: a transposed identifier writes a well-formed row in the wrong place; a dropped `- 1` reprocesses
one block per batch. Neither panics, neither fails a test, and both are ruled out once the types differ.

**An invariant checked at the edge stays checked.** A `PoolSize` cannot exist without being non-zero, so
nothing downstream re-validates it or has to trust a comment — that is
[principle-validate-at-edge](principle-validate-at-edge.md) in the type system rather than in discipline.

**It costs nothing at runtime**: a tuple struct has the primitive's layout, and only the validating constructor
runs a check, once, at the boundary. **The documentation cannot go stale**, because it is the signature.

## Pragmatism Caveat

Wrap a value that has an invariant, a unit, or a confusable sibling; a newtype with nothing to distinguish is ceremony:

- **No sibling, no invariant, no newtype.** A free-form description, a log message, an operator-supplied label:
  nothing to swap them with, nothing to check. Leave them `String`.
- **Named struct fields blunt the swap hazard** positional parameters create. Two values that are genuinely the
  same kind playing different roles want a struct with named fields, not two newtypes differing in name only.
- **A newtype is not a validator for external state.** "Does this table exist?", "is this revision active?"
  depend on the world, not the value. Those stay runtime checks in the domain.
- **Keep validation off hot paths.** The check runs on every construction: right at a boundary, wrong per row.
- **If a newtype forces `*_unchecked` calls at ordinary call sites, the boundary is in the wrong place.** Move
  construction to the edge the value actually enters through; see [rust-fn-unchecked](rust-fn-unchecked.md).

## Checklist

Before committing code, verify:

- [ ] Every domain value with an invariant, a unit or base, or a confusable same-typed sibling is a newtype
- [ ] The wrapped field is private, so construction cannot bypass the invariant
- [ ] The validating constructor is `FromStr` or `TryFrom`; there is no second, parallel validator
- [ ] Deserialization runs the same check (`#[serde(try_from = "...")]`), rather than trusting the wire form
- [ ] The newtype is constructed at the boundary the value enters through, and nowhere else
- [ ] A conversion between two newtypes (half-open to inclusive, name to prefix) exists in exactly one function
- [ ] `Display`, `AsRef`, and the primitive's other conveniences are provided, so callers never reach for the inner value
- [ ] No newtype was added to a value with nothing to confuse it with and no invariant to carry

## References

- [principle-type-driven-design](principle-type-driven-design.md) - Foundation: A newtype makes an invalid value unrepresentable
- [principle-validate-at-edge](principle-validate-at-edge.md) - Foundation: Constructed at the edge, never re-checked downstream
- [principle-least-surprise](principle-least-surprise.md) - Foundation: A signature saying `&str` twice surprises the caller who transposes them
- [rust-fn-unchecked](rust-fn-unchecked.md) - Related: The narrow cases where construction may skip the validating constructor, and the comment that must accompany it
- [pattern-builder](pattern-builder.md) - Related: Construction with multiple required fields

## External References

- [Rust API Guidelines — Newtypes](https://rust-lang.github.io/api-guidelines/type-safety.html#newtypes-provide-static-distinctions-c-newtype)
- [Parse, Don't Validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
- [The Ultimate Guide to Rust Newtypes](https://www.howtocodeit.com/guides/ultimate-guide-rust-newtypes)
