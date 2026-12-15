---
name: "error-reporting"
description: "Declaring error types with thiserror: variant forms, #[source], one enum per function, declared beside it. Load when defining an error type or variant"
type: "core"
scope: "global"
---

# Error Reporting Patterns

## 1. Derive `thiserror::Error` Fully Qualified

**ALWAYS** write `#[derive(Debug, thiserror::Error)]`.

```rust
// ✅ Good — resolves to the derive macro no matter what `Error` means in this module
#[derive(Debug, thiserror::Error)]
pub enum IngestBlockError { /* ... */ }

// ❌ Bad — the import collides with any local `Error` type and the derive silently
// resolves to whichever won the name
use thiserror::Error;

#[derive(Debug, Error)]
pub enum Error { /* ... */ }
```

## 2. Enum for Several Sources, Struct for One

An enum when the operation has multiple distinct failure modes; a struct when it has exactly one.

```rust
// ✅ Good — enum: the operation fails in two distinguishable ways
#[derive(Debug, thiserror::Error)]
pub enum IngestBlockError {
    #[error("Failed to write the block into the table cache")]
    CacheWrite(#[source] CacheError),

    #[error("Failed to fetch the block from the RPC endpoint")]
    RpcFetch(#[source] alloy::transports::TransportError),
}

// ✅ Good — struct: a single source needs no variant to select between
#[derive(Debug, thiserror::Error)]
#[error("Failed to query the RPC endpoint for the chain tip")]
pub struct ResolveTipError(#[source] pub alloy::transports::TransportError);
```

## 3. Variant Forms: Tuple by Default, Named for Context

**ALWAYS** use tuple form for a single-field variant. Use named fields only when the message carries context
alongside the source.

```rust
// ✅ Good — tuple form; a lone source field gains nothing from a name
#[derive(Debug, thiserror::Error)]
pub enum GetBlockError {
    #[error("Failed to fetch the block header from the RPC endpoint")]
    RpcGetHeader(#[source] alloy::transports::TransportError),

    #[error("Failed to read the block from the table cache")]
    Cache(#[source] crate::cache::CacheError),
}

// ✅ Good — named fields; the message needs values the source does not carry
#[derive(Debug, thiserror::Error)]
pub enum ScanRangeError {
    #[error("Invalid table name '{name}'")]
    InvalidTableName { name: String, source: TableNameError },

    #[error("Failed to fetch blocks for range '{start}..{end}'")]
    FetchRange { start: u64, end: u64, source: alloy::transports::TransportError },
}
```

## 4. Wrap Source Errors in Domain Variants

**ALWAYS** wrap an underlying error in a variant that names what this layer was attempting. Returning a
dependency's error type propagates the failure without the step that caused it.

```rust
// ✅ Good — every failure arrives as a variant naming the step that produced it
pub async fn rollback_to(&self, height: u64) -> Result<(), RollbackError> {
    let mut batch = self
        .cache
        .begin_batch()
        .await
        .map_err(RollbackError::BatchBegin)?;

    let retracted = crate::cache::retract_above(&mut batch, height)
        .await
        .map_err(RollbackError::CacheRetract)?;

    // ...
}

// ❌ Bad — the caller receives a bare cache error and cannot tell whether the write
// batch failed to open or the retraction failed to run
pub async fn rollback_to(&self, height: u64) -> Result<(), CacheError> {
    let mut batch = self.cache.begin_batch().await?;
    // ...
}
```

## 5. No `#[from]`, No `From` Implementations

**DO NOT** use `#[from]` or write a manual `From` impl unless explicitly required. Explicit `.map_err()` shows
where wrapping happens and prevents an unrelated call from silently converting into a variant that misnames it.

```rust
// ✅ Good — the wrapping site is visible at the call
#[derive(Debug, thiserror::Error)]
pub enum AppendBlockError {
    #[error("Failed to append the block rows to the table cache")]
    AppendRows(#[source] CacheError),
}

crate::cache::append(&self.cache, rows)
    .await
    .map_err(AppendBlockError::AppendRows)?;

// ❌ Bad — every `?` on a `CacheError` in the function becomes this variant, so an
// unrelated read failure reports itself as a failed append
#[derive(Debug, thiserror::Error)]
pub enum AppendBlockError {
    #[error("Failed to append the block rows to the table cache")]
    AppendRows(#[from] CacheError),
}

crate::cache::append(&self.cache, rows).await?;
```

## 6. Always Mark the Source With `#[source]`

**MANDATORY**: every wrapped error is reachable through `std::error::Error::source()`. A field that is not
annotated ends the chain, so the cause never reaches a log line or an error response.

```rust
// ✅ Good — the chain survives to the formatter
#[derive(Debug, thiserror::Error)]
pub enum AppendBlockError {
    #[error("Failed to open the cache write batch")]
    BatchBegin(#[source] CacheError),
}

// ❌ Bad — the cause is stored but invisible: `.source()` returns `None` and the log
// says only "Failed to open the cache write batch"
#[derive(Debug, thiserror::Error)]
pub enum AppendBlockError {
    #[error("Failed to open the cache write batch")]
    BatchBegin(CacheError),
}
```

With named fields, `thiserror` treats a field named `source` as the source automatically, so the attribute is
redundant (but harmless) there. **Prefer naming the field `source`.** Any other name (`error`, `inner`,
`cause`) **MUST** carry `#[source]`.

```rust
// ✅ Good — field named `source`; the attribute may be written or omitted
#[derive(Debug, thiserror::Error)]
pub enum WriteTableError {
    #[error("Failed to write rows for table '{name}'")]
    Write { name: String, source: CacheError },
}

// ❌ Bad — field not named `source` and not annotated, so the chain ends here
#[derive(Debug, thiserror::Error)]
pub enum WriteTableError {
    #[error("Failed to write rows for table '{name}'")]
    Write { name: String, error: CacheError },
}
```

## 7. Never Embed the Source in the Display String

**MANDATORY**: when a field is the `#[source]`, do **NOT** reference it from `#[error("...")]` via `{0}`,
`{1}`, or `{source}`. A formatter that walks the error chain already appends `.source()`, so
embedding it prints the same sentence twice in every report. Context fields other than the source are
included as normal.

```rust
// ✅ Good — the message describes this level only; the cause arrives via the chain
#[derive(Debug, thiserror::Error)]
#[error("Invalid address for {name}")]
pub struct InvalidAddrError {
    pub name: String,
    #[source]
    pub source: std::net::AddrParseError,
}

// ❌ Bad — renders as "Invalid address for api: invalid socket address | Caused by:
// invalid socket address"
#[derive(Debug, thiserror::Error)]
#[error("Invalid address for {name}: {source}")]
pub struct InvalidAddrError {
    pub name: String,
    #[source]
    pub source: std::net::AddrParseError,
}
```

## 8. Name the Closure Parameter `err`

**ALWAYS** bind the error as `err` in `.map_err()`, **NEVER** `e`, unless it shadows a binding already in scope.

```rust
// ✅ Good — the closure names the value it binds
crate::fetch::range(&self.client, start, end)
    .await
    .map_err(|err| ScanRangeError::FetchRange { start, end, source: err })?;

// ✅ Good — a tuple variant needs no closure at all
crate::cache::block_at(&self.cache, height)
    .await
    .map_err(GetBlockError::Cache)?;

// ❌ Bad — a single letter that says nothing about what it holds, in a closure long
// enough that the reader has to scroll back to find out
crate::fetch::range(&self.client, start, end)
    .await
    .map_err(|e| ScanRangeError::FetchRange { start, end, source: e })?;
```

## 9. One Variant Per Error Source

**NEVER** reuse one variant for more than one error source. Each variant describes a single, specific failure
condition.

```rust
// ✅ Good — the variant name identifies which step failed
#[derive(Debug, thiserror::Error)]
pub enum AppendBlockError {
    #[error("Failed to open the cache write batch")]
    BatchBegin(#[source] CacheError),

    #[error("Failed to append the block rows to the table cache")]
    AppendRows(#[source] CacheError),

    #[error("Failed to commit the cache write batch")]
    BatchCommit(#[source] CacheError),
}

// ❌ Bad — every cache call reports the same variant, so an operator reading
// "Cache error" cannot tell a failed commit from a failed append
#[derive(Debug, thiserror::Error)]
pub enum AppendBlockError {
    #[error("Cache error")]
    Cache(#[source] CacheError),
}
```

## 10. One Error Enum Per Fallible Function

**Prefer** one error type per fallible function or closely related operation. Reuse a type only when the
sharing functions can return **ALL** of its variants.

```rust
// ✅ Good — dedicated error type per operation
pub async fn ingest_block(&self) -> Result<(), IngestBlockError> { /* ... */ }
pub async fn append_block(&self) -> Result<(), AppendBlockError> { /* ... */ }

// 🔶 Acceptable — shared type where both functions can return both variants
#[derive(Debug, thiserror::Error)]
pub enum BatchError {
    #[error("Failed to open the cache write batch")]
    Begin(#[source] CacheError),

    #[error("Failed to commit the cache write batch")]
    Commit(#[source] CacheError),
}

// ❌ Bad — variants are half-unreachable from each caller, so every `match` handles
// cases the function it called cannot produce
#[derive(Debug, thiserror::Error)]
pub enum SharedError {
    #[error("Failed to decode the block payload")]
    Decode(#[source] DecodeError), // only `operation_a` returns this

    #[error("Table not found")]
    TableNotFound, // only `operation_b` returns this
}
```

## 11. Errors Live With the Function That Returns Them

**MANDATORY**: an error type is declared in the same module as the function that returns it, immediately
**after** that function or `impl` block.

The error and the function are one unit: the variants enumerate exactly the ways that function fails, so a
change to either is a change to both. Splitting them across files means every edit to a failure path is a
two-file edit, and the compiler cannot tell you when they drift apart.

```rust
// ✅ Good — the error follows the function it belongs to
pub async fn ingest_block(&self, hash: &BlockHash) -> Result<(), IngestBlockError> {
    // ...
}

/// Errors returned by [`ingest_block`].
#[derive(Debug, thiserror::Error)]
pub enum IngestBlockError {
    #[error("Failed to write the block into the table cache")]
    CacheWrite(#[source] CacheError),

    #[error("Failed to fetch the block from the RPC endpoint")]
    RpcFetch(#[source] alloy::transports::TransportError),
}
```

**An `error.rs` module is not a home for a collection of error types.** It is permitted only for an error the
module itself owns — a crate-level `Error` that its public API returns, or a shared response type — and that
file holds **one** type.

```rust
// ❌ Bad — error.rs as a bucket. Adding a failure path becomes a two-file edit, and a
// variant that stops being constructed is invisible because nothing nearby shows what
// still returns it.
//
// src/error.rs
pub enum IngestBlockError { /* ... */ }
pub enum GetBlockError { /* ... */ }
pub enum RollbackError { /* ... */ }

// 🔶 Acceptable — error.rs holding the one error the crate itself surfaces
//
// src/error.rs
/// Errors surfaced by this crate's public API.
#[derive(Debug, thiserror::Error)]
pub enum Error { /* ... */ }
```

The test is ownership, not the filename: ask which function's failure this type describes. If the answer names
one function, the type belongs next to it. If the answer is "the crate", `error.rs` is where it lives.

## 12. No Unused Error Variants

**MANDATORY**: every variant is constructed somewhere. Remove one that is not, immediately.

```rust
// ❌ Bad — `NotFound` is never constructed, so every caller writes a match arm for a
// failure that cannot happen, and the type lies about what the function does
#[derive(Debug, thiserror::Error)]
pub enum GetBlockError {
    #[error("Failed to read the block from the table cache")]
    Cache(#[source] CacheError),

    #[error("Block not found")]
    NotFound,
}
```

## 13. Error Documentation Template

**MANDATORY**: document each variant as brief description, when it occurs, optional causes, optional
guarantees (transaction semantics, retry safety).

```rust
#[derive(Debug, thiserror::Error)]
pub enum AppendBlockError {
    /// Parent block is absent from the cache
    ///
    /// Occurs when appending a block whose parent was never ingested, which means the
    /// caller skipped a height or replayed across a gap. Detected by comparing the
    /// block's parent hash against the cached tip.
    #[error("Parent block with hash '{0}' is not cached")]
    ParentNotCached(BlockHash),

    /// Failed to commit the write batch after the rows were staged
    ///
    /// On commit failure the cache discards the whole batch, so neither the appended
    /// rows nor the tip advance were persisted.
    ///
    /// Possible causes:
    /// - The backing store rejected the write
    /// - A concurrent rollback retracted the range mid-batch
    /// - The batch exceeded the configured size limit
    ///
    /// Safe to retry from the beginning: no partial state was persisted.
    #[error("Failed to commit the cache write batch")]
    BatchCommit(#[source] CacheError),
}
```

## 14. No `BoxError` or `Box<dyn Error>`

**DO NOT** use `BoxError`, `Box<dyn Error>`, or similar type erasure in production code. It discards the type,
so callers cannot match on the failure and the structure of the error is invisible at the signature.

```rust
// ✅ Good — the source type is part of the contract, so a caller can match on it
#[derive(Debug, thiserror::Error)]
pub enum ScanRangeError {
    #[error("Failed to fetch blocks for range '{start}..{end}'")]
    FetchRange { start: u64, end: u64, source: crate::fetch::FetchRangeError },
}

// ❌ Bad — a caller that must distinguish "not found" from "store unreachable" is left
// with a string comparison on the message
#[derive(Debug, thiserror::Error)]
pub enum ScanRangeError {
    #[error("Failed to fetch blocks")]
    FetchRange { start: u64, end: u64, source: BoxError },
}
```

**Exception:** prototyping and proof-of-concept work may use `BoxError` temporarily. It **MUST** be replaced
with concrete types before merging to main, carry a `TODO` naming the replacement, and be raised in review.

```rust
// 🔶 Acceptable — prototype only, and the TODO is what keeps it from shipping
#[derive(Debug, thiserror::Error)]
pub enum PrototypeError {
    // TODO: replace BoxError with a concrete source type before production
    #[error("Failed to decode block")]
    Decode(BoxError),
}
```

## Checklist

Before committing error handling code, verify:

- [ ] All error types use `#[derive(Debug, thiserror::Error)]`
- [ ] Enums used for multiple error sources, structs for single sources
- [ ] Tuple form used for single-field variants (unless named fields provide context)
- [ ] All underlying errors are wrapped with domain-specific variants
- [ ] No `#[from]` attributes or `From` implementations (unless explicitly required)
- [ ] All wrapped errors use `#[source]`, or are named `source` in a named-field variant
- [ ] Source fields are NOT referenced in `#[error("...")]` format strings (no `{0}`, `{source}` when `#[source]` is present)
- [ ] Closure parameters in `.map_err()` are named `err` (not `e`)
- [ ] Each error variant is used for a single, distinct error source
- [ ] One error type per function (or shared only when all variants are common)
- [ ] Each error type is declared in the same module as the function that returns it, immediately after it
- [ ] No `error.rs` holds a collection of per-function error types; it holds at most the one error the module
      itself owns
- [ ] No unused error variants exist
- [ ] All error variants are fully documented following the template
- [ ] No `BoxError` or `Box<dyn Error>` in production code

## References

- [error-handling](error-handling.md) - Related: Propagating and recovering from the errors declared here
