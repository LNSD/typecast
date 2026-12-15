---
name: "rust-mods-files"
description: "Module file layout without mod.rs: a named module file beside its directory, declaring its sub-modules and re-exporting their public types. Load when creating a module, adding a sub-module, or splitting a file that has grown"
type: "core"
scope: "global"
---

# Module Files

Where a module's files sit and what the named module file carries. The invariants behind these rules are
stated in [rust-mods](rust-mods.md).

## 1. Never Use `mod.rs`

**DO NOT** use `mod.rs` files. A module with sub-modules is a named file sitting next to a directory of the
same name.

```
// ❌ Bad — every module is a file called mod.rs, so an editor's tab bar and a stack trace
// both say "mod.rs" and neither says which module you are looking at.
src/
  segments/
    mod.rs         // Segment module code and sub-module declarations
    segment_id.rs
    writer.rs
```

```
// ✅ Good — the file name is the module name, so it is findable by search and unambiguous
// in a trace.
src/
  segments.rs      // Segment module code and sub-module declarations
  segments/
    segment_id.rs
    writer.rs
```

Two kinds of file keep `mod.rs`, and neither is production source:

- **Test modules.** Every top-level file in a `tests/` directory compiles as its own test binary, so a module
  shared between suites has nowhere outside the directory to be declared from. Test module trees therefore use
  `mod.rs`, in `tests/` and in `#[cfg(test)]` trees under `src/` alike.
- **Generated code.** A generator emits the tree it emits, and a checked-in generated directory is not
  restructured by hand.

Nothing else qualifies. A `mod.rs` in production source is a violation however deep in the tree it sits.

## 2. The Module File Declares Its Children and Re-Exports Them

The named module file declares its sub-modules and re-exports their public types; sub-module files carry one
concern each.

```rust
// ✅ Good — callers depend on `segments::SegmentId`, so moving `SegmentId` between
// sub-modules stays an edit to one re-export line rather than a change at every call site.

// In src/segments.rs
mod segment_id;
mod writer;

pub use self::{
    segment_id::SegmentId,
    writer::SegmentWriter,
};

// In src/segments/segment_id.rs
/// Identifier of a segment within a revision.
#[derive(Debug, Clone)]
pub struct SegmentId(String);
```

The re-export is the module's public surface. A type a caller outside is meant to name is re-exported here; a
type only the sub-modules use is not.

Code the module file carries beyond its declarations and re-exports is reachable only downward, never from
the sub-modules it declares ([rust-mods-graph](rust-mods-graph.md)).

## Checklist

Before committing code, verify:

- [ ] No `mod.rs` file exists in production source; the only ones are in test trees and generated directories
- [ ] Named module files (e.g. `segments.rs`) sit next to directories of the same name
- [ ] Sub-modules are declared with `mod` in the parent module file
- [ ] Types callers outside the module need are re-exported from it with `pub use self::`

## References

- [rust-mods](rust-mods.md) - Extends: The invariants these rules make operational
- [rust-mods-graph](rust-mods-graph.md) - Related: Which references between these files are legal
- [rust-mods-members](rust-mods-members.md) - Related: Order of the items inside one module file
- [rust-imports](rust-imports.md) - Related: Owns the prologue and the `self::` re-export form
