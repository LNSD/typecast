---
name: code-test
description: Run targeted tests after format/check/clippy are green. Defaults to the tests of the edited crate; escalates to the workspace only on explicit signals, and runs the doctests when a doc comment's example or a public item changed.
allowed-tools: Bash(just test:*) Bash(just test-doc:*) Bash(cargo nextest run:*) Bash(cargo nextest list:*)
---

# Code Testing Skill

Runs project tests via cargo-nextest. Install with `just install-cargo-nextest` if missing.

## Prerequisite

**`/code-format` and `/code-check` must be green first.** If dirty, return to `/code-check` — compile/clippy issues are faster and cheaper to surface there than via a test build.

## Scope Selection

Pick the first row whose **blast radius** covers the change — the set of code paths a mistake in this change could plausibly break. Broader rows are escalations; invoke them only when a signal pushes the radius outward.

| Blast radius                                                | Command                           |
|-------------------------------------------------------------|-----------------------------------|
| None (docs/comments only, no doctest touched)               | Skip; state why                   |
| Internal to one crate (no public-API or shared-type impact) | `cargo nextest run -p <crate>`    |
| Reaches callers (dependent crates may break)                | `just test`                       |
| A doctest, or a public item a doctest uses                  | `just test-doc`                   |

**Signals that push the radius outward (from "internal" to "reaches callers"):**
- Changed signature, visibility, or semantics of a `pub` item (fn, trait, struct field, enum variant, macro).
- Changed the code a macro generates, which every crate using the macro compiles.
- Edited a crate that others in the workspace depend on.
- Changed `Cargo.toml` / `Cargo.lock` / feature flags.

If none fire, the change is internal — the edited crate's tests are enough.

**A filter that ran zero tests is no evidence.** `just test` warns instead of failing when nothing matches, so a crate with no tests yet passes. Read the summary line: a run reported as passing must have run the tests the change needs.

## Commands

| Command                           | Purpose                                                              |
|-----------------------------------|----------------------------------------------------------------------|
| `cargo nextest run -p <crate>`    | Default. The tests of one crate.                                      |
| `just test`                       | Every test in the workspace. Reserve for escalations and pre-PR sweeps. |
| `just test-doc`                   | Doctests, which nextest does not run.                                 |

Flags (append to a nextest command): `-p <crate>`, `-E '<filter>'`, `test_name` substring, `-- --show-output`.

## Anti-patterns

- Running tests before `/code-check` is green.
- Using `just test` (workspace) when the change is internal to a single crate — use the per-crate command.
- Reporting a run that matched no test as a pass.
- Using `cargo test` for anything but doctests — always `cargo nextest run` or a justfile wrapper.
- Skipping `just test-doc` after changing a doc comment's example or an item it uses.
- Skipping tests on a behavior change (docs/comments-only is the only acceptable skip).

## Pre-approved commands

Runnable without user permission: `cargo nextest run -p <crate>`, `just test`, `just test-doc`.

## Next Steps

After tests pass: run `/code-rules-check` on the changeset, then review and commit.
