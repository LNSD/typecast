---
name: feat-validate
description: Verify that a feat doc aligns with the implementation. Use when asking about feature implementation status, or to check that documented functionality exists in code and has test coverage
---

# Feature Validate Skill

This skill verifies that documented functionality is actually implemented in the codebase and that the implementation aligns with what's documented. It also checks for test coverage and warns about untested functionality.

## When to Use This Skill

Verifies a feat doc against the code: does the documented behaviour actually exist, and is it tested?
For the *declared* maturity of a feature, which is a frontmatter field rather than a fact about the code,
use `/feat-status`.

Use this skill when:
- User explicitly asks to verify a feat doc against implementation
- Auditing existing feat docs for accuracy
- Checking if documented functionality has test coverage
- Validating that code matches what's documented

## Verification Scope

A feature of a macro library is mostly what a macro accepts and what it generates. Verify ALL documented capabilities:

| Type | Examples | What to Verify |
|------|----------|----------------|
| **Macros and attributes** | A derive, an attribute, an option of one | Name, accepted syntax, where it may be written |
| **Generated items** | A DTO type, a conversion impl | Name, fields, visibility, the traits implemented |
| **Functions and traits** | A public trait, a helper | Signature, bounds, return type |
| **Errors** | A rejected declaration, a failed conversion | The condition, the message, where it is reported |
| **Configuration** | A cargo feature, a default | Name, default, what it switches |

### 1. Functionality Verification

Each capability described in the doc MUST exist in production code:
- A documented macro, attribute or option is accepted as written in the doc
- The generated items are the ones the doc describes
- Documented constraints and limitations are enforced, with the documented error

### 2. Production Code Review

- Locate implementation files from the Architecture and Code References sections
- Verify the documented macros, attributes and public items exist
- Check that documented behavior matches implementation
- Expand a documented example when the doc's claim is about generated code, and read the expansion

### 3. Test Coverage Review

- Search for tests covering each documented capability
- Search for tests of the documented rejections: a declaration the doc says is refused must have a test that it is
- Assess if existing tests cover happy path and critical corner cases
- Suggest specific test enhancements when gaps are found

### Test Coverage Philosophy: "Just the Right Amount"

**Must Have (HIGH priority)**:
- Happy path for each documented capability
- Error handling for documented failure modes
- Critical corner cases mentioned in the Limitations section

**Should Have (MEDIUM priority)**:
- Edge cases for documented options (empty, generic, nested, boundary values)
- Interactions between documented options

**Not Required**:
- Exhaustive permutation testing
- Trivial variations of already-covered scenarios
- Implementation details not exposed in documentation

### 4. Misalignment Detection

- Flag documented features that don't exist in code
- Flag implemented features that behave differently than documented
- Flag missing test coverage for documented scenarios

## Verification Workflow

1. **Parse the feat doc.** Extract the documented capabilities from Usage, the constraints from Limitations, and the file paths from Code References.
2. **Verify production code.** Read the implementation files, match each documented capability to its implementation, and check that documented constraints are enforced.
3. **Review test coverage.** Use the Grep tool to search for the macro, attribute and item names the doc uses, in test modules and test directories.
4. **Generate the report.**

## Report Format

```markdown
## Feature Implementation Verification: <filename>

### Functionality Verification

| Documented Capability | Implementation | Status |
|-----------------------|----------------|--------|
| A DTO field can be renamed | `<file>:<item>` | ✅ VERIFIED |
| A renamed field converts in both directions | `<file>:<item>` | ✅ VERIFIED |
| Renaming to an existing field is rejected | NOT FOUND | ❌ MISSING |

### Test Coverage

| Documented Capability | Tests Found | Status |
|-----------------------|-------------|--------|
| Rename on one DTO | Yes | ✅ COVERED |
| Rejected duplicate name | No | ⚠️ NO TESTS |

### Suggested Test Enhancements

| Priority | Scenario | Type | Rationale |
|----------|----------|------|-----------|
| ⚠️ HIGH | Duplicate name is a compile error | Corner case | Documented but untested |
| MEDIUM | Rename on a generic type | Corner case | Boundary condition |

### Misalignments Found

1. **MISSING IMPLEMENTATION**: Renaming to an existing field compiles instead of being rejected
2. **BEHAVIOR DIFFERENCE**: Docs say the error points at the attribute, but it points at the type

### Verdict: PASS/FAIL
- Misalignments found: X
- ⚠️ Test coverage warnings: Y (missing critical tests)
```

## Enhancement Priority Criteria

**⚠️ HIGH Priority** - Issue WARNING, suggest immediately:
- No happy path test for a documented capability
- Documented error handling has no test
- Critical corner case from the Limitations section untested

**MEDIUM Priority** - Suggest as improvement:
- Edge cases for optional parameters
- Boundary value testing
- Interactions between documented options

**LOW Priority** - Note but don't emphasize:
- Additional variations of covered scenarios
- Non-critical edge cases

When suggesting an enhancement, be specific about the scenario, classify it as happy path or corner case, and say
why it matters. Missing HIGH priority tests always trigger a ⚠️ WARNING in the report.

## Pre-approved Commands

These tools/commands can run without user permission:
- Read tool for feat docs and source files
- Grep tool for searching implementations and tests
- Glob tool for finding files

## Next Steps

After verification:

1. **If misalignments found** - Either fix the docs or fix the implementation
2. **If test coverage warnings** - Consider adding tests or documenting the gap
3. **If all passes** - Feature doc is verified and ready for commit
