# typecast - Agent Guide

Typecast is a Rust library for seamless type casting and transformation between data structures. It generates
data transfer object (DTO) types from a domain type, and the conversions between the two, with macros, so that
neither is written nor kept in step by hand.

The design is not settled. The macros, their syntax and the crate layout are decided in `docs/arch/`, one
requirement document or decision record at a time, before the code that implements them. Do not infer a design
that is not recorded there, and do not infer structure that is not on disk.

## The Goal: Ergonomics

**How typecast feels to use is the point of the library. User experience and ergonomics come first, ahead of
every other design concern.** A developer can already write a DTO and its conversions by hand. Typecast earns
its place only if using it is plainly easier, clearer and safer than that.

The user is the developer who writes a declaration, reads the compiler's answer, and lives with the generated
code. Judge every decision from that seat:

- **The declaration reads as intent.** Someone who has never seen typecast can tell what a declaration produces.
  The common case needs the least syntax, and nothing has to be stated twice.
- **The defaults are the ones a user would guess.** A user reaches for an option only to say something unusual.
- **A mistake is answered at the mistake.** A compile error points at the user's own code, says what is wrong
  in the user's terms, and says what to write instead. An error that surfaces inside generated code is a bug.
- **The generated code holds no surprise.** It is what the user would have written by hand, it shows up well in
  rustdoc and in the editor, and it costs little to compile.
- **The surface stays small.** A feature that makes the common case harder to read or to learn needs a strong
  reason to exist.

When ergonomics conflicts with another concern, such as a simpler implementation, internal elegance, fewer
lines in the macro, or a faster path to a feature, ergonomics wins. The implementation absorbs the complexity
so the user does not. A trade against it is made on purpose: record it in an ADR in `docs/arch/`, with what the
user loses and why.

What this asks of each kind of work:

- A PRD states the experience it wants, as the declaration a user writes and the errors a user sees.
- An ADR that chooses a syntax, a default or an error shows the alternatives as a user would write them, and
  argues the choice from the user's seat.
- A change to anything a user touches shows the before and after from the user's side: the declaration, the
  error text, the generated item.
- A review treats a confusing declaration, a surprising default or an unhelpful error as a defect, not as taste.

## Quick Start

If you are an AI agent working on this repository, follow these rules first:

1. Invoke `/code-rules` before planning or coding. Load the `docs/code/` rules that govern the affected crate or concern, and the accepted decision records in `docs/arch/` that bind it.
2. Use skills for common operations. Invoke `/code-format`, `/code-check`, `/code-test`, `/code-rules-check`, `/docs-rules`, `/docs-rules-check`, `/feat-discovery`, `/feat-validate`, or `/feat-status` instead of inventing direct commands.
3. Follow the validation order: format, check, clippy, then targeted tests when warranted.
4. Fix all compile errors and clippy warnings. Do not leave known warnings behind.
5. Keep changes small, compliant with the code rules, and aligned with the architecture and feature docs.
6. Judge every choice a user can see by [The Goal: Ergonomics](#the-goal-ergonomics). It outranks implementation convenience.

Testing default: run tests only after `/code-format` and `/code-check` are green. Default to the tests of the edited crate. Escalate to the workspace only for public API changes, shared types, or manifest changes.

## Workspace

The root `Cargo.toml` holds the workspace configuration and the package metadata every crate inherits. Crates
live under `crates/`, each in a directory named after its package. Members are listed alphabetically.

`justfile` is the command authority. Use `just --list` to discover recipes; do not duplicate their
implementation in documentation.

## Authority Order

When guidance conflicts, use this precedence:

1. Skills in `.agents/skills/` define command workflows, flags, escalation rules, and operational details.
2. `AGENTS.md` defines repository-level workflow, policy, and navigation.
3. `docs/code/` defines the authoritative code rules. An accepted decision record in `docs/arch/` binds code
   the same way.
4. `docs/feat/` defines authoritative feature behavior, once a feature ships.
5. Any other document in `docs/arch/` records what was required or decided, and binds nothing.
6. Other docs are supporting context.

Do not duplicate command recipes in project docs. Put command behavior in the relevant skill and link to it by skill name.

## Canonical Resources

| Resource | Purpose |
|---|---|
| `AGENTS.md` | Project-level agent policy and workflow |
| `.agents/skills/` | Canonical command workflows and operational instructions |
| `.claude/` | Claude Code settings; `.claude/skills` is a compatibility symlink to `.agents/skills/` |
| `docs/arch/` | Architecture documents written before and while a feature is built: product requirements (PRDs) and decision records (ADRs), numbered in one shared sequence |
| `docs/code/` | Authoritative code rules |
| `docs/feat/` | Authoritative feature documentation |
| `docs/__meta__/` | Specs: the rules for writing each corpus under `docs/` and the skills, a prose `.md` plus the JSON half `lorecraft check` applies |

## Skill Routing

Use the relevant skill before running covered operations:

| Need | Skill |
|---|---|
| Load the code rules before work | `/code-rules` |
| Check a changeset against the rules | `/code-rules-check` |
| Format Rust | `/code-format` |
| Check compilation and clippy | `/code-check` |
| Run targeted tests | `/code-test` |
| Deep review before a PR | `/code-review` |
| Apply a Writer's patches, or squash and push a part | `/code-integrate` |
| Rebase a stack of part branches onto a new base | `/code-restack` |
| Bring open PRs that are behind main up to date | `/code-sync` |
| Load feature context | `/feat-discovery` |
| Validate feature implementation | `/feat-validate` |
| Inspect feature maturity | `/feat-status` |
| Load the doc rules before writing, a PRD or an ADR included | `/docs-rules` |
| Check a document against the doc rules | `/docs-rules-check` |
| Write or change a spec in `docs/__meta__/` | `/docs-rules-creator` |
| Write or check an agent skill | `/skills-check` |
| Commit message help | `/commit` |

Only run direct `cargo`, `just`, or tool-specific commands when no skill covers the operation, or when the skill explicitly instructs you to run that command.

## Development Workflow

Follow this workflow for code changes, feature work, and bug fixes:

1. Research the code. Identify affected crates, modules, architecture documents, feature docs, tests, and existing patterns.
2. Start from the architecture documents. A feature is built to its PRD and ADRs in `docs/arch/`. When the change needs a requirement or a decision that is not recorded, write the document first, through `/docs-rules`.
3. Invoke `/code-rules`. Load the crate-specific, core, architectural, or principle rules that match the task before drafting a plan or editing code.
4. Load feature context when shipped behavior is involved. Use `/feat-discovery` for feature semantics and `/feat-validate` when checking implementation against documented behavior.
5. Plan from loaded guidance. The plan must reflect repository conventions for module layout, error handling, documentation, tests, and validation boundaries.
6. Implement the smallest correct change. Prefer clear, type-safe, maintainable code over clever abstractions.
7. Run `/code-format` after each coherent edit chunk and before checks.
8. Run `/code-check`. Fix compile errors first, then clippy warnings. Re-run until clean.
9. Run `/code-test` only after format/check/clippy are clean, using the smallest scope justified by the blast radius.
10. Run `/code-rules-check` once the implementation is complete. It checks the changeset against the rules in `docs/code/` and reports violations with the document behind each one. Fix every finding, or record why the deviation is deliberate.
11. Complete by documenting skipped tests or checks and calling out residual risk. Use `/code-review` when the change is large or risky enough to need bugs, regressions, security, and soundness examined as well.

If validation fails, fix the issue and return to `/code-format`, then `/code-check`, then `/code-test` as needed.

## Planning Requirements

Plans must be grounded in the loaded rules and the recorded decisions, not assumptions. This applies equally when the user explicitly asks for a plan.

Before drafting a plan, agents must:

1. Understand the request and likely affected crates.
2. Read the PRD and the ADRs in `docs/arch/` that the request touches.
3. Invoke `/code-rules` for the relevant implementation guidance.
4. Load the boundary rules when the change parses external input, such as the tokens a macro receives.
5. Write down what the user writes and sees after the change, and check it against [The Goal: Ergonomics](#the-goal-ergonomics).
6. Ask a concise question if requirements are ambiguous enough that implementation would be guesswork.

Skipping `/code-rules` commonly causes invalid plans, such as using the wrong module layout, error pattern, or validation boundary.

## Validation Gates

Use these gates before considering work complete:

| Gate | Requirement |
|---|---|
| Format | `/code-format` after edits and before checks |
| Check | `/code-check` after formatting; compile errors must be fixed |
| Clippy | `/code-check` clippy path; warnings must be fixed |
| Tests | `/code-test` after checks are green; default to the edited crate |
| Rules | `/code-rules-check` after tests pass; every violation fixed or justified |
| Docs write | `/docs-rules` before writing or editing anything under `docs/` |
| Docs rules | `/docs-rules-check` after editing anything under `docs/`; `lorecraft check` decides the mechanical rules |

Do not run tests before compile and clippy checks are clean. Do not broaden test or check scope for convenience; broaden only when the skill's blast-radius signals apply. A test filter that ran zero tests is no evidence.

## Coding Principles

The `principle-*` documents are the design rules. Their `/code-rules` catalog descriptions state each rule in
full, so loading the catalog gives you all of them; read a full document when you need its examples or its
Pragmatism Caveat to argue a decision.

## Documentation Rules

- The code rules in `docs/code/` are authoritative for implementation style; "code rules" and "code guidelines" name the same corpus.
- Architecture documents in `docs/arch/` come before the code: a PRD states what a feature must do and why, and an ADR states how it is built and why. An accepted ADR binds code like a code rule.
- Feat docs in `docs/feat/` are authoritative for shipped behavior. A feat doc links the PRD and the ADRs it comes from; an architecture document never links a feat doc.
- If code and docs disagree, fix the code or update the doc in the same change.
- Use `/docs-rules` before writing or editing anything under `docs/`; it routes to the specs that govern the document.
- Use `/docs-rules-check` after editing anything under `docs/`; it resolves a document's specs from its path.
- Use `/feat-discovery` for feature context before behavior changes.
- Use `/feat-validate` to check documented functionality against implementation and tests.
- Use `/feat-status` when asked about maturity, readiness, or implementation status.

## Commits and Pull Requests

Commit only when requested, through the `/commit` skill: Conventional Commits, signed, with a DCO sign-off, and
no AI attribution or session links. A pull request holds exactly one commit; its title is the commit title, and
its description is the commit body without the `Signed-off-by:` trailer, followed by the issue links.
`CONTRIBUTING.md` states the rest.

## Essential Conventions

- Never expose secrets, keys, or credentials.
- Validate external input at boundaries; keep trusted domain code simple.
- Preserve type safety. Prefer types that prevent invalid states.
- Keep docs and code in sync in the same change.

## Project References

- Project overview: `README.md`
- Documentation entry point: `docs/README.md`
