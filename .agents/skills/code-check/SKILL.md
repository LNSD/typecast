---
name: code-check
description: Validate and lint Rust code after changes. Use after editing Rust files, when user mentions compilation errors, type checking, linting, clippy warnings, or before commits/PRs. Prefers IDE/rust-analyzer diagnostics when available, defaults to per-crate `just` commands, and auto-fixes clippy lints with `--fix`.
allowed-tools: Bash(just check:*) Bash(just check-crate:*) Bash(just clippy:*) Bash(just clippy-crate:*) mcp__ide__getDiagnostics LSP
---

# Code Checking Skill

This skill provides code validation and linting operations for the project codebase. It is optimized for **minimum wall-clock time to first error**: cheapest signal first, per-crate over workspace whenever possible, auto-fix before hand-fix.

## When to Use This Skill

Use this skill when you need to:
- Validate Rust code after making changes
- Surface compilation errors without a full build
- Lint code with clippy (and auto-apply machine-applicable fixes)
- Ensure code quality before commits or PRs

## Command Selection: Three-Stage Funnel

Run the stages in order. Move to the next stage only after the current one is clean.

```
Stage 0 (optional)                   Stage 1 — mandatory             Stage 2 — mandatory
rust-analyzer-lsp diagnostics   →    just check-crate (per crate) →  just clippy-crate --fix … (per crate)
(via mcp__ide__getDiagnostics)       ↑ escalate to check only     ↑ escalate to clippy --fix … only
                                       on blast-radius signals          on blast-radius signals
```

**Default to per-crate.** Iterate over edited crates — do not collapse them into a workspace command. `just check` / `just clippy` compile every crate in the workspace and are only faster when a blast-radius signal fires.

**Crate derivation.** Map an edited file path to the package whose `Cargo.toml` is its nearest ancestor: `crates/typecast/**` → `typecast`. Include every edited crate.

### Blast-radius escalation (Stages 1 and 2)

Escalate from per-crate to workspace commands only when one of these signals is present:

| Signal                           | Meaning                                                                                                         |
|----------------------------------|-----------------------------------------------------------------------------------------------------------------|
| **Foundation crate edited**      | Crate that others in the workspace depend on. Changes may break unseen dependents.                              |
| **Public API change**            | Trait signature change, removed/renamed public item, breaking type change. Downstream consumers break silently. |
| **Cargo manifest change**        | Workspace-level `Cargo.toml`/`Cargo.lock`, or a crate's `[dependencies]`/`[features]` altered.                  |
| **Suspected dependent breakage** | Per-crate check passed but you have concrete reason to think other crates may now fail to compile.              |

If no signal fires, stay per-crate.

## Stage 0 — Rust-analyzer Diagnostics (Fast Path)

Stage 0 reads diagnostics rust-analyzer has already computed in the background. It is near-instant because it does not invoke cargo.

Use this stage only when the current agent runtime exposes Rust IDE or LSP diagnostics. Treat absence of these tools as normal and continue to Stage 1.

**Probe availability.** Call `mcp__ide__getDiagnostics` once with no `uri`. If it returns (even an empty array), diagnostics are live — proceed. If it errors or is not available in the session, skip Stage 0 and go to Stage 1. Do not treat absence as failure.

**Per-file diagnostics.** For each edited Rust file, call `mcp__ide__getDiagnostics` with `uri=file://<absolute-path>`. Fix reported errors and warnings before moving on.

**Supplementary LSP operations.** While fixing, the `LSP` tool (also provided by `rust-analyzer-lsp`) exposes `hover`, `documentSymbol`, `goToDefinition`, `findReferences`, etc., which help locate related code. These are navigational — they are not a substitute for diagnostics.

**Stage 0 is advisory, never terminal.** Stage 1 remains mandatory even when Stage 0 is clean: rust-analyzer may be stale, and `--all-targets` catches tests/examples/benches that rust-analyzer typically skips by default.

## Available Commands

### Check Rust Code
```bash
just check [EXTRA_FLAGS]
```
Checks Rust code using `cargo check --all-targets`. Runs the compiler without producing binaries. Use only when a blast-radius signal fires.

Examples:
- `just check` — check all Rust code
- `just check --release` — check with release optimizations

### Check Specific Crate
```bash
just check-crate <CRATE> [EXTRA_FLAGS]
```
Checks one crate with all its targets using `cargo check --package <CRATE> --all-targets`. This is the **default** Stage 1 command.

Examples:
- `just check-crate typecast`
- `just check-crate typecast --release`

### Lint Rust Code (Clippy) with Auto-fix
```bash
just clippy [EXTRA_FLAGS]
```
Lints all Rust code using `cargo clippy --all-targets`. Use only when a blast-radius signal fires.

Examples:
- `just clippy --fix --allow-dirty --allow-staged` — standard escalated auto-fix pass
- `just clippy` — residue pass (after `--fix`) to surface remaining warnings
- `just clippy -- -D warnings` — treat warnings as errors

### Lint Specific Crate (Clippy) with Auto-fix
```bash
just clippy-crate <CRATE> [EXTRA_FLAGS]
```
Lints one crate using `cargo clippy --package <CRATE> --all-targets --no-deps`. This is the **default** Stage 2 command.

`--no-deps` restricts analysis to the specified crate:
- **Faster execution**: skip checking dependency code you don't control
- **Focused output**: only warnings from your crate, not transitive dependencies
- **Actionable results**: every warning is in code you can fix

Examples:
- `just clippy-crate typecast --fix --allow-dirty --allow-staged` — standard auto-fix pass
- `just clippy-crate typecast` — residue pass after `--fix`
- `just clippy-crate typecast -- -D warnings`

#### Auto-fix semantics

`cargo clippy --fix` automatically rewrites the source to apply all *machine-applicable* suggestions (unused imports, redundant clones, idiomatic rewrites, etc.). After the auto-fix pass:
- **Residual warnings remain for hand-fixing.** Not every lint has a machine-applicable suggestion. Re-run the same command **without `--fix`** to list the residue, then hand-fix.
- **Formatting may shift.** Re-run `/code-format` after `--fix` applied changes.
- **`--allow-dirty --allow-staged` are required** because the dev workflow always has uncommitted changes when this skill runs; without them cargo refuses to modify files.

## Notes

### MANDATORY: Run Checks After Changes

You MUST run checks after making code changes. Follow the three-stage funnel above.

Before considering a task complete: all checks MUST pass AND all clippy warnings MUST be fixed (either auto-fixed or hand-fixed).

### Example Workflows

**Common case (edits inside one crate, no escalation):**
Edits in `crates/typecast/src/…` that change no public item; no Cargo manifest changes.

1. Format changes: use `/code-format` skill.
2. **Stage 0** — probe `mcp__ide__getDiagnostics`. If available:
   - Call with each edited file's `file://` URI. Fix reported issues.
3. **Stage 1** — per-crate check:
   - `just check-crate typecast` → fix errors → repeat until clean.
4. **Stage 2** — per-crate clippy auto-fix:
   - `just clippy-crate typecast --fix --allow-dirty --allow-staged`
   - If warnings remain: re-run without `--fix`, hand-fix the residue.
5. Re-run `/code-format` if `--fix` changed source.
6. Done when: zero errors AND zero warnings in every edited crate.

**Escalation case (public API change in a crate others depend on):**
Edit in `crates/typecast/src/…` changing a trait signature, with other workspace crates depending on it. Blast-radius signals 1 and 2 fire.

1. Format changes: use `/code-format` skill.
2. **Stage 0** — probe `mcp__ide__getDiagnostics`; fix any surfaced issues in the edited files.
3. **Stage 1 (escalated)** — workspace check:
   - `just check` → fix errors in the edited crate and every dependent that broke → repeat until clean.
4. **Stage 2 (escalated)** — workspace clippy auto-fix:
   - `just clippy --fix --allow-dirty --allow-staged`
   - If warnings remain: `just clippy` (no `--fix`), hand-fix the residue.
5. Re-run `/code-format` if `--fix` changed source.
6. Done when: zero errors AND zero warnings across the workspace.

## Common Mistakes to Avoid

### Anti-patterns
- **Never run `cargo check` directly** — use `just check-crate` or `just check`.
- **Never run `cargo clippy` directly** — the justfile adds proper flags like `--no-deps`.
- **Never default to `just check` / `just clippy` for convenience** — workspace commands compile every crate in the repo. Use them only when a blast-radius signal fires.
- **Never skip Stage 1 just because Stage 0 is clean** — rust-analyzer may be stale, and `--all-targets` catches coverage gaps (tests, examples, benches).
- **Never run clippy without `--fix` on the first pass** — wastes cycles on machine-applicable lints a tool would fix.
- **Never pass `--fix` without `--allow-dirty --allow-staged`** — cargo will refuse to modify files in a dirty working tree.
- **Never ignore clippy warnings** — clippy is enforced in CI; warnings will fail the build.

### Best practices
- Start with Stage 0 when `rust-analyzer-lsp` is installed and `mcp__ide__getDiagnostics` responds — the fastest way to surface errors.
- Default to per-crate commands for every edited crate; escalate to workspace commands only on a blast-radius signal.
- Always use `--fix --allow-dirty --allow-staged` on the first clippy pass; re-run without `--fix` to list residue.
- Fix compilation errors (Stage 1) before running clippy (Stage 2).
- Run the full funnel when you finish a coherent chunk of work or before committing.
- Document any warnings you genuinely cannot fix (rare exception).

## Pre-approved Commands

These commands can run without user permission:
- `mcp__ide__getDiagnostics` — read-only; provided by the `rust-analyzer-lsp` plugin.
- `LSP` tool operations against `.rs` files — read-only; also powered by `rust-analyzer-lsp`.
- `just check` — safe, read-only compilation check.
- `just check-crate <crate>` — safe, read-only compilation check.
- `just clippy` — safe, read-only linting.
- `just clippy-crate <crate>` — safe, read-only linting.
- `just clippy --fix --allow-dirty --allow-staged` — lint with auto-apply of machine-applicable fixes; affects only source files already being edited in the current workflow.
- `just clippy-crate <crate> --fix --allow-dirty --allow-staged` — same, scoped to one crate.

## Next Steps

After all checks pass:
1. **Run targeted tests when warranted** → Use `/code-test`
2. **Check the changeset against the rules** → Use `/code-rules-check`
3. **Commit changes** → Ensure all checks are green first
