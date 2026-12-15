---
name: "error-handling"
description: "Propagating and recovering errors: unwrap/expect ban, pattern matching, justifying a discarded error. Load when handling a Result or Option"
type: "core"
scope: "global"
---

# Error Handling Patterns

## 1. Never `.unwrap()` or `.expect()` in Production

**ABSOLUTELY CRITICAL - ZERO TOLERANCE POLICY**

**DO NOT** use `.unwrap()` or `.expect()` in a production code path unless you can prove the operation cannot
fail. A panic kills the process: destructors and cleanup are skipped, an in-flight transaction is abandoned
mid-write, a dependent component in a distributed system fails with it, and the panic message carries less
about the failure than the error it discarded.

```rust
// ❌ Bad — a missing file or one malformed byte takes down the process, and the panic
// reports less than the io::Error it threw away
pub fn get_config(path: &str) -> Config {
    let contents = std::fs::read_to_string(path).unwrap();
    serde_json::from_str(&contents).unwrap()
}

// ❌ Bad — a message does not make the panic acceptable; this still aborts the process
pub fn get_config(path: &str) -> Config {
    let contents = std::fs::read_to_string(path).expect("failed to read config");
    serde_json::from_str(&contents).expect("failed to parse config")
}

// ✅ Good — the caller decides what a missing or malformed config means
pub fn get_config(path: &str) -> Result<Config, ConfigError> {
    let contents = std::fs::read_to_string(path).map_err(ConfigError::ReadFailed)?;
    let config = serde_json::from_str(&contents).map_err(ConfigError::ParseFailed)?;
    Ok(config)
}
```

**Code review red flag:** any `.unwrap()` or `.expect()` in a production path is rejected unless a code
invariant makes the failure impossible, and that invariant is written down where it is assumed:

1. **Proof of safety** - a logical analysis or type-system guarantee that the operation cannot fail
2. **`// SAFETY:` comment on the full statement** - placed immediately above the statement that holds the
   `.unwrap()`/`.expect()` (not on the message string), naming the invariant that makes the panic impossible,
   so a reviewer can check the claim and a later change to the invariant has a searchable site to re-examine

Do **not** add a `# Panics` rustdoc section for such a call. The invariant makes it unreachable, so a `# Panics`
section would document a failure that cannot occur and mislead the caller. `# Panics` is for a panic that a
caller can actually trigger ([rust-docs-rustdoc](rust-docs-rustdoc.md)); a provably-unreachable `.expect()` is
not one. If the failure *can* happen, the call is not provably safe: return a `Result` instead.

**Even when it is provably safe, prefer refactoring to eliminate it entirely.**

```rust
// ✅ Good — the invariant sits above the statement, not buried in the expect message, and no
// # Panics section is written because the lock is private and never held across a panic.
// SAFETY: `self.state` is only locked here and in `record`, both of which drop the guard before
// returning, so the mutex can never be poisoned.
let mut state = self.state.lock().expect("state mutex poisoned");
```

A genuinely fallible construction is the case that fits neither. Building an HTTP client can fail when the
platform's TLS backend will not initialize, and no code invariant rules that out. A `// SAFETY:` comment would
assert something the code does not guarantee, and a `# Panics` section would document a panic the caller can
neither provoke through its arguments nor prevent. The honest form is a `Result` the caller propagates, built
at the composition root where a constructor already returns one.

```rust
// ❌ Bad — the failure is real (a missing TLS backend), so the SAFETY comment overclaims and the
// `.expect()` turns an environment problem into a process abort.
// SAFETY: the client always builds.
let http = reqwest::Client::builder().build().expect("archive client builds");

// ✅ Good — the constructor is fallible, so the caller decides what a missing backend means.
fn with_default_http() -> Result<Self, reqwest::Error> {
    let http = reqwest::Client::builder().build()?;
    Ok(Self::new(http))
}
```

## 2. Prefer Pattern Matching

**ALWAYS** handle `Result` and `Option` by matching. The type system is your ally - use it.

### `let-else` for an Early Return

```rust
// ✅ Good — the failure exits immediately and `path` is a value, not an Option, below
pub async fn get_block(&self, hash: &BlockHash) -> Result<BlockData, GetBlockError> {
    let Some(height) = self.cache.height_of(hash).await? else {
        return Err(GetBlockError::BlockNotFound { hash: *hash });
    };

    self.cache.block_at(height).await
}
```

### `match` for Multiple Cases

```rust
// ✅ Good — each failure maps to the response it deserves, and a new DbError variant
// breaks the build instead of silently taking the catch-all
pub fn handle_result(result: Result<String, DbError>) -> Response {
    match result {
        Ok(data) => Response::success(data),
        Err(DbError::NotFound) => Response::not_found(),
        Err(DbError::ConnectionFailed) => Response::retry_later(),
        Err(err) => Response::error(err),
    }
}
```

### `if let` for a Single Case

```rust
// ✅ Good — the one failing case is handled where it happens, and the success case
// needs no branch
pub fn record_failure(report: &mut Report, result: Result<(), Error>) {
    if let Err(err) = result {
        report.failures.push(err);
    }
}
```

### Combinators for Transformation Chains

```rust
// ✅ Good — the absent case produces a value instead of a branch
pub fn worker_name(&self, id: &ExtractorId) -> String {
    self.extractors
        .get(id)
        .map(|extractor| extractor.name.clone())
        .unwrap_or_else(|| format!("unknown-{id}"))
}

// ✅ Good — `ok_or` turns a missing value into the error that names it
pub fn require_config(config: Option<Config>) -> Result<Config, Error> {
    config.ok_or(Error::ConfigMissing)
}
```

## 3. A Discarded Error Carries a Justification

Dropping a `Result` — `let _ = fallible();`, `.ok()`, an `Err(_)` arm that does not propagate — is a decision,
and it is invisible unless it is written down. The next reader cannot tell a considered discard from a bug,
so every one carries a comment naming **what would break if the error escaped**.

```rust
// ❌ Bad — a silent discard. Nothing distinguishes this from a forgotten `?`,
// and the failure it swallows never appears anywhere.
let _ = self.sink.send(update).await;
```

```rust
// ✅ Good — the comment names what the discard protects, so the cost of the lost
// error can be weighed.
// A closed receiver means the client hung up mid-turn; the range outlives the
// subscription on purpose, and failing here would abort work already committed.
let _ = self.sink.send(update).await;
```

Discarding is not a way to avoid handling an error. If the failure matters to the caller, propagate it. The comment is only for the case where
losing it is genuinely correct. What the comment must say is governed by
[rust-docs-comments](rust-docs-comments.md).

## 4. Test Code Exception

**EXCEPTION**: `.expect()` with a descriptive message is **acceptable and recommended in test code**. A test
should fail loudly when a precondition is not met, and the message names which one.

Message format: `"<operation> should <expected behavior>"`. Never use `.unwrap()`, even in tests.

```rust
// ✅ Good — a failure names the step that broke without opening the test
#[tokio::test]
async fn append_block_with_valid_rows_succeeds() {
    //* Given
    let cache = temp_cache().await;
    let rows = block_rows(17_000_000);

    //* When
    let height = append_block(&cache, rows)
        .await
        .expect("append should succeed with valid rows");

    //* Then
    let retrieved = block_at(&cache, height)
        .await
        .expect("should read back the appended block")
        .expect("block should exist in the cache");

    assert_eq!(retrieved.height, height);
}

// ❌ Bad — the panic points at a line number and nothing else, so a red CI run does not
// say whether creation, retrieval, or existence failed
#[tokio::test]
async fn test_append_block() {
    let cache = temp_cache().await;
    let height = append_block(&cache, rows).await.unwrap();
    let retrieved = block_at(&cache, height).await.unwrap().unwrap();
    assert_eq!(retrieved.height, height);
}
```

## Checklist

Before committing Rust code, verify:

- [ ] **ZERO `.unwrap()` calls in production code paths**
- [ ] **ZERO `.expect()` calls in production code (except provably safe with documentation)**
- [ ] Pattern matching used for all `Result` and `Option` handling
- [ ] `let-else` used for early returns from `Option`
- [ ] `match` used for explicit multi-branch handling
- [ ] `if let` used for single-case handling
- [ ] Combinators (`.map()`, `.ok_or()`, `.and_then()`) used appropriately
- [ ] Every discarded `Result` (`let _ =`, `.ok()`, a non-propagating `Err(_)` arm) carries a comment naming
      what would break if the error escaped
- [ ] Test code uses `.expect()` with descriptive messages (NOT `.unwrap()`)
- [ ] Every unwrap/expect in production code carries a `// SAFETY:` comment on its full statement naming the
      invariant that makes the panic impossible, plus a logical or type-system proof of safety
- [ ] No `# Panics` section is added for a provably-unreachable unwrap/expect; the `// SAFETY:` comment is what
      documents it
- [ ] Functions return `Result<T, E>` for all fallible operations
- [ ] Error types provide rich context (see [error-reporting](error-reporting.md))
- [ ] No panic-inducing code without documentation and proof

## References

- [error-reporting](error-reporting.md) - Related: Declaring the error types propagated here
- [rust-docs-rustdoc](rust-docs-rustdoc.md) - Related: Owns the `# Panics` section, and when a provably-safe
  unwrap/expect omits it
