---
name: "pattern-typestate"
description: "Typestate pattern — model state machines with distinct types to enforce valid transitions at compile time. Load when designing workflows, pipelines, or objects with lifecycle states"
type: "core"
scope: "global"
---

# Typestate Pattern (State Machines with Types)

## Rule

Use distinct types for each state to prevent invalid transitions at compile time. When an object has a lifecycle (created → started → completed), each phase is a separate type, so only the operations valid in that state exist.

A struct that guards transitions with a status enum and runtime assertions catches invalid transitions only at runtime. Replace the enum with distinct types that consume `self` on transition, making an invalid transition a compile error.

## Examples

```rust
// ❌ Bad — runtime state checking, panics on invalid transition
pub struct Range {
    status: RangeStatus,
    // ...
}

impl Range {
    pub fn start(&mut self) {
        assert_eq!(self.status, RangeStatus::Pending); // Runtime panic!
        self.status = RangeStatus::Active;
    }

    pub fn complete(&mut self) {
        assert_eq!(self.status, RangeStatus::Active); // Runtime panic!
        self.status = RangeStatus::Settled;
    }
}

// Nothing prevents calling complete() on a Scheduled range at compile time
```

```rust
// ✅ Good — type system enforces valid state transitions
pub struct PendingRange { id: RangeId, config: RangeConfig }
pub struct ActiveRange { id: RangeId, config: RangeConfig, started_at: Instant }
pub struct SettledRange { id: RangeId, config: RangeConfig, started_at: Instant, completed_at: Instant }

impl PendingRange {
    pub fn start(self) -> ActiveRange {
        ActiveRange { id: self.id, config: self.config, started_at: Instant::now() }
    }
}

impl ActiveRange {
    pub fn complete(self) -> SettledRange {
        SettledRange {
            id: self.id,
            config: self.config,
            started_at: self.started_at,
            completed_at: Instant::now(),
        }
    }
}

// Usage:
let range = PendingRange::new(id, config);
let range = range.start();       // PendingRange -> ActiveRange
let range = range.complete();    // ActiveRange -> SettledRange
// range.start();              // Compile error — SettledRange has no start()
```

```rust
// ✅ Good — typestate with shared data via a generic parameter
pub struct Range<S> {
    id: RangeId,
    config: RangeConfig,
    state: S,
}

pub struct Pending;
pub struct Active { started_at: Instant }
pub struct Settled { started_at: Instant, completed_at: Instant }

impl Range<Pending> {
    pub fn start(self) -> Range<Active> {
        Range { id: self.id, config: self.config, state: Active { started_at: Instant::now() } }
    }
}

impl Range<Active> {
    pub fn complete(self) -> Range<Settled> {
        Range {
            id: self.id,
            config: self.config,
            state: Settled { started_at: self.state.started_at, completed_at: Instant::now() },
        }
    }
}
```

## Why It Matters

Runtime state assertions are invisible to the compiler: they fail only when the wrong code path executes, which may happen first in production under specific conditions. Typestate turns an invalid transition into a compile error, eliminating an entire class of logic bugs, and the type signature documents which operations are valid in each state — enforcement and documentation in one.

## Pragmatism Caveat

Not every stateful object needs typestate. An object with two states, or simple well-tested transitions, may be simpler as a status enum with clear documentation. Apply typestate when invalid transitions would cause serious bugs, when the state machine is complex enough that runtime assertions are easy to forget, or when multiple callers might not know the correct transition order. For objects stored in collections or databases (where a single concrete type is needed), a status enum is often the practical choice — typestate works best for in-memory, linear workflows.

## Checklist

Before committing code, verify:

- [ ] State transitions consume `self` (move semantics) to prevent reuse of the old state
- [ ] Each state type only exposes operations valid for that state
- [ ] No runtime assertions (`assert!`, `panic!`) for state validity that the type system could enforce
- [ ] State-specific data is only present in the types where it exists (e.g., `started_at` only in `Running`)
- [ ] Simple two-state objects or database-stored entities use status enums when typestate adds unnecessary complexity

## References

- [principle-type-driven-design](principle-type-driven-design.md) - Foundation: Design principle this pattern implements
- [pattern-builder](pattern-builder.md) - Related: Builder pattern can use typestate for compile-time required field enforcement
