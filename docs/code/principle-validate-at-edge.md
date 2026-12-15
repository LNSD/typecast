---
name: "principle-validate-at-edge"
description: "Validate at the Edge (hard shell, soft core) — parse untrusted input once at the boundary. Load when designing handlers, parsing config or CLI input, or decoding provider payloads"
type: "principle"
scope: "global"
---

# Validate at the Edge (Hard Shell, Soft Core)

## Rule

Every value that enters from outside — an admin API request, a CLI argument, a config file, an environment
variable, a table schema, a provider's RPC payload, SQL text — arrives untrusted and typed wider than
reality. Parse it **once**, at the boundary, into a type the rest of the code can trust. Past that point, no
function re-checks. The boundary is the hard shell; the domain is the soft core. Concretely:

- Parsing lives in `FromStr` or `TryFrom`, not in a standalone `parse` function and not in the handler body.
  That is the one place a newtype's invariant is established, and it is what clap's `value_parser`, serde's
  `try_from`, and `?` all compose with.
- A handler's job is to turn a request into domain types and hand them on. Domain functions take the parsed
  types, never the raw request.
- Malformed input degrades into a typed error at the edge — a rejected request, a refused deploy, a logged and
  skipped record — never a panic in a extractor three layers down.
- Unit and convention conversions happen once, at the boundary: hex string to bytes, exclusive end to
  inclusive, seconds to `Duration`.

## Examples

1. **Parse into domain types at the boundary; the domain trusts them**
   A handler receives strings. Everything past it receives meaning.

```rust
// ❌ Bad — the domain function takes raw strings and validates them itself. Every other
// caller must remember to do the same, and the one that forgot shipped a run that
// backfilled from block 0 because an empty string parsed to a default.
async fn schedule_backfill(table: &str, from: &str, to: &str) -> Result<RangeId, ScheduleError> {
    if table.is_empty() {
        return Err(ScheduleError::MissingTable);
    }
    let from: u64 = from.parse().map_err(|_| ScheduleError::BadRange)?;
    let to: u64 = to.parse().map_err(|_| ScheduleError::BadRange)?;
    if from > to {
        return Err(ScheduleError::BadRange);
    }
    // ...domain logic, finally
}
```

```rust
// ✅ Good — the invariants live in FromStr; the handler parses; the domain trusts.
// Every path into the domain goes through the same types, including internal replay.
impl std::str::FromStr for TableName {
    type Err = ParseTableNameError;

    fn from_str(input: &str) -> Result<Self, Self::Err> {
        if input.is_empty() {
            return Err(ParseTableNameError::Empty);
        }
        if !input.chars().all(|c| c.is_ascii_lowercase() || c == '_') {
            return Err(ParseTableNameError::IllegalCharacter);
        }
        Ok(Self(input.to_owned()))
    }
}

// Boundary
async fn handle_backfill(request: BackfillRequest) -> Result<Json<RangeId>, ErrorResponse> {
    let table = request.table.parse().map_err(Error::from)?;
    let range = BlockRange::try_from((request.from, request.to)).map_err(Error::from)?;
    Ok(Json(schedule_backfill(table, range).await?))
}

// Domain — no defensive checks; the types carry the proof
async fn schedule_backfill(table: TableName, range: BlockRange) -> Result<RangeId, ScheduleError> {}
```

2. **Cross-field constraints belong to a composite type**
   A relationship between two fields is an invariant of the pair, so the pair is the type.

```rust
// ❌ Bad — the ordering check sits in the one function that happened to need it,
// and the exclusive/inclusive convention is re-decided at every call site.
async fn scan(from: BlockNumber, to: BlockNumber) -> Result<Vec<Row>, ScanError> {
    if from > to {
        return Err(ScanError::InvertedRange);
    }
    // is `to` inclusive here? the caller two modules up assumed it was not
}
```

```rust
// ✅ Good — the pair is a type, the ordering is its invariant, and the convention is
// stated once and carried in the name.
/// A half-open block range: `first` included, `end` excluded.
pub struct BlockRange {
    first: BlockNumber,
    end: BlockNumber,
}

impl TryFrom<(u64, u64)> for BlockRange {
    type Error = ParseBlockRangeError;

    fn try_from((first, end): (u64, u64)) -> Result<Self, Self::Error> {
        if first >= end {
            return Err(ParseBlockRangeError::Empty { first, end });
        }
        Ok(Self { first: BlockNumber(first), end: BlockNumber(end) })
    }
}

async fn scan(range: BlockRange) -> Result<Vec<Row>, ScanError> {}
```

3. **Configuration is deserialized into validated types, once**
   A config value checked wherever it is consumed is a config value that is eventually consumed somewhere new.

```rust
// ❌ Bad — the raw config is trusted, and every consumer re-checks the parts it uses.
// The consumer added last did not, and a zero pool size deadlocked the extractor on boot
// with no error message at all.
#[derive(Deserialize)]
pub struct DatabaseConfig {
    pub url: String,
    pub pool_size: u32,
}

pub async fn connect(config: &DatabaseConfig) -> Result<Pool, ConnectError> {
    if config.url.is_empty() {
        return Err(ConnectError::MissingUrl);
    }
    if config.pool_size == 0 {
        return Err(ConnectError::BadPoolSize);
    }
    Pool::connect(&config.url, config.pool_size).await
}
```

```rust
// ✅ Good — deserialization is the boundary. An invalid file fails at load, naming the
// field and the reason, before a single connection is attempted.
#[derive(Deserialize)]
pub struct DatabaseConfig {
    pub url: DatabaseUrl,
    pub pool_size: PoolSize,
}

#[derive(Deserialize)]
#[serde(try_from = "u32")]
pub struct PoolSize(NonZeroU32);

impl TryFrom<u32> for PoolSize {
    type Error = ParsePoolSizeError;

    fn try_from(value: u32) -> Result<Self, Self::Error> {
        NonZeroU32::new(value).map(Self).ok_or(ParsePoolSizeError::Zero)
    }
}

pub async fn connect(config: &DatabaseConfig) -> Result<Pool, ConnectError> {
    Pool::connect(config.url.as_str(), config.pool_size.get()).await
}
```

4. **A malformed external payload degrades; it does not take the process down**
   A provider is a foreign system. It will eventually send something its own documentation does not describe.

```rust
// ❌ Bad — the payload is trusted to have the shape the type claims. One endpoint
// returning a null where the schema promised a string panics the extraction task,
// the supervisor restarts it, it reads the same block, and the run crash-loops.
fn decode_block(raw: &serde_json::Value) -> Block {
    Block {
        number: raw["number"].as_u64().unwrap(),
        hash: raw["hash"].as_str().unwrap().parse().unwrap(),
    }
}
```

```rust
// ✅ Good — decoding is fallible at the edge, and the failure carries what is needed
// to act on it: which block, which endpoint, what was wrong.
fn decode_block(raw: &serde_json::Value) -> Result<Block, DecodeBlockError> {
    let number = raw
        .get("number")
        .and_then(serde_json::Value::as_u64)
        .ok_or(DecodeBlockError::MissingField { field: "number" })?;
    let hash = raw
        .get("hash")
        .and_then(serde_json::Value::as_str)
        .ok_or(DecodeBlockError::MissingField { field: "hash" })?
        .parse()
        .map_err(DecodeBlockError::Hash)?;
    Ok(Block { number: BlockNumber(number), hash })
}
```

## Why It Matters

This system sits between untrusted providers, user-authored schemas and SQL, and an operator-facing API, any
of which can produce a value the types do not describe: a null where a string was promised, a schema column
named like a reserved one, a range whose end precedes its start. Trusted where they land, the failure surfaces
somewhere else entirely — a panic in a extractor caused by a request accepted minutes earlier, with nothing in
the log tying the two together.

A single narrow point also localizes the fix. When a provider changes a field's shape, the one decode site is
what changes, and a failed decode is a recorded, skipped record rather than a crash-looping run. Because the
invariant lives in `FromStr`, every entry point that reaches the same domain — the API, the CLI, the internal
replay path — enforces it identically, for free. Scattered per-layer checks buy the opposite: three partial
contracts, and the union of them is nobody's job.

## Pragmatism Caveat

The signal for where a check belongs is what it depends on:

- **Depends only on the incoming value → the edge**: shape, required fields, formats, ranges, and cross-field
  constraints within one payload.
- **Depends on external state → the domain**: "does this table already exist?", "is this revision still
  active?", "is there capacity for another run?". These need the world, and the edge does not have it.

Do not push state-dependent checks into the boundary, and do not let shape checks leak past it. Do not
re-validate in the soft core: a function taking a parsed type does not check its fields again. An undocumented
re-validation is dead code that hides where the real contract lives.

## Checklist

Before committing code, verify:

- [ ] Every invariant is established in `FromStr` or `TryFrom`, not in a handler body or a standalone `parse`
- [ ] Handlers parse the request into domain types; domain functions take the parsed types, never raw input
- [ ] Cross-field constraints are invariants of a composite type, not checks in one function that needed them
- [ ] Config and CLI input are deserialized into validated types at load; consumers do not re-check
- [ ] Foreign payloads are decoded fallibly, with errors naming the field and the context, never `unwrap`
- [ ] Downstream functions contain zero re-validation of what the boundary guaranteed
- [ ] Unit and convention conversions (hex to bytes, exclusive to inclusive) happen once, at the boundary
- [ ] Checks that require external state stay in the domain

## References

- [principle-type-driven-design](principle-type-driven-design.md) - Related: The edge produces the validated
  types that make illegal states unrepresentable
- [principle-least-surprise](principle-least-surprise.md) - Related: A function whose parameter is a parsed type
  must behave as though it trusts it

## External References

- [Parse, Don't Validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
- [Using Types To Guarantee Domain Invariants](https://lpalmieri.com/posts/2020-12-11-zero-to-production-6-domain-modelling/)
- [Architecture Patterns with Python (O'Reilly)](https://www.oreilly.com/library/view/architecture-patterns-with/9781492052197/)
