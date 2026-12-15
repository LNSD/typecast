---
name: "rust-fn-params"
description: "Parameter order: a context comes first, after only the receiver, unless a trait fixes the signature. Load when adding a ctx or context parameter to a function, or reordering a signature"
type: "core"
scope: "global"
---

# Function Parameter Order

**A context is the first parameter of the function.** A reader finds it without scanning the signature, and
every call site reads the same way: what the call runs within, then what it operates on.

Function names and receivers are owned by [rust-fn](rust-fn.md). This document is about where a context sits
among the parameters.

## 1. A Context Precedes the Values It Serves

A context is what a function runs within: request or job state, a session, an execution environment, usually
named `ctx`. It goes before every value the function operates on. A context appended to an existing signature
is moved to the front in that same change, because the position otherwise records the order the parameters
were added in, and the next reader has to look for it. Several contexts stay together at the front.

```rust
// ❌ Bad — the context trails the data, so every helper in the module puts it somewhere different.
pub fn decode_logs(logs: LogStream, ctx: &DecodeCtx) -> RecordBatchStream {}
```

```rust
// ✅ Good — the context leads, and the call reads `decode_logs(&ctx, logs)` like its neighbours.
pub fn decode_logs(ctx: &DecodeCtx, logs: LogStream) -> RecordBatchStream {}
```

A value the function merely reads a field from, or transforms and returns, is not a context, whatever its type
is called. A label passed in for an error message is an ordinary parameter too.

## 2. Only the Receiver Goes Before a Context

A method's receiver is first because the language requires it, so the context takes the next position.

```rust
// ✅ Good — the receiver is first by syntax, and the context is the first parameter after it.
pub async fn resolve_ranges(&self, ctx: &ScanCtx, table: &TableRef) -> Result<Vec<BlockRange>, ResolveError> {}
```

## 3. A Trait Signature Overrides the Order

An implementation writes the parameters in the order its trait declares, as with
`poll(self: Pin<&mut Self>, cx: &mut Context<'_>)` on `std::future::Future`. A trait declared elsewhere is not ours to
reorder. A trait this workspace declares follows [§1](#1-a-context-precedes-the-values-it-serves).

## Checklist

Before committing code, verify:

- [ ] Every new or changed signature with a context parameter lists it before the values it operates on
- [ ] Only `self` appears before a context, except where a third-party trait fixes the order
- [ ] A signature with several contexts keeps them together at the front

## References

- [rust-fn](rust-fn.md) - Extends: Function names, receivers, and the `std` conventions signatures follow
- [principle-least-surprise](principle-least-surprise.md) - Foundation: Why a signature should read the way its
  neighbours do
