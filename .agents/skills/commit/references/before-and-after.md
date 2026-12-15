# Before and after

Referenced from [SKILL.md](SKILL.md) section *Before and After*. Same distinction throughout: the
*before* line names what was edited, the *after* line names what changed for the project and for the
people and agents using it.

The examples are illustrative: they show the shape of a good message in typecast's subject matter, not
commits that exist in its history or features it has.

## A whole message, from the user's seat

**A failed conversion did not say which field it stopped at.** The branch closed an issue that showed the
DTO, the error, and why the error was useless to the caller. The first message was written from the diff
anyway:

```
fix(typecast): carry the field name through the conversion error

A generated fallible conversion wraps each field's error, so the wrapping must keep the field's identity; the error path dropped it for nested DTOs.

- `ConversionError::field` walks every nested conversion on the way out, not only the outermost one
- Errors whose path is empty are reported against the type itself
- A field converted through two DTOs reports both segments
- Add `FieldPath::push`, which records a segment as the error is propagated
- State the rule in `docs/feat/`, and pin it with unit tests and doctests
```

Every sentence is true, and a reader still cannot say what went wrong for whom. The summary is the
mechanism in the abstract; two bullets name internal types; one lists the documents and tests the diff
already shows. Written from what the issue reported:

```
fix(typecast): name the nested field a failed conversion stopped at

Converting an `OrderDto` whose `customer.email` was not a valid address failed with "invalid email" and nothing else. A caller validating a request could not tell which of its fields to report. The cause: the error kept the field name only for the outermost type.

- A failed conversion names the full path to the field, such as `customer.email`, instead of the bare reason
- A failure in the type's own check, with no field behind it, is reported against the type, so an empty path is never printed
- A field reached through two DTOs is named with both segments, because either one alone matches more than one field
```

The symptom is reproducible from the summary alone, and each bullet is an error a caller receives and what
it now says.

## Titles

**A reordered DTO traded the values of two fields.**

| | |
|---|---|
| Before | `refactor(typecast): match generated fields by name` |
| After | `fix(typecast): stop a reordered DTO swapping two fields of the same type` |

The first names a matching change, which the diff shows in one line. The second names what a conversion
stopped doing to every DTO that lists its fields in its own order.

**The code rule corpus arrived from an existing setup, deliberately vendored.**

| | |
|---|---|
| Before | `docs(code): copy in 17 code rules` |
| After | `docs(code): give agents the code rules this workspace is held to` |

Counting files is the diff's job. The second says what the documents are for, which is why copying
rather than writing from scratch was correct.

**The repository gained CI running format, clippy and tests.**

| | |
|---|---|
| Before | `chore(ci): add ci.yml with six jobs` |
| After | `chore(ci): gate every change on clippy and the tests` |

The first describes a file. The second states the new guarantee: the checks are a gate, not a
suggestion written in prose.

**Field names stopped being plain strings inside the macro.**

| | |
|---|---|
| Before | `refactor(typecast): replace String with a FieldName newtype` |
| After | `refactor(typecast): stop a rename accepting a name that is not an identifier` |

The first is a type swap. The second is the mistake the swap made unrepresentable, which is the
part worth protecting from a well-meaning future edit.

**An option that leaves a domain field out of a DTO.**

| | |
|---|---|
| Before | `feat(typecast): add a skip option` |
| After | `feat(typecast): keep a domain field out of a DTO` |

The first describes an option. The second names what a developer can now do without writing the DTO by
hand.

## Bullets

From the commit that let a conversion fail instead of panicking.

Before:

```
- Add `TryFromDto` to `convert.rs`
- Call `validate` on each field before assignment
```

After:

```
- Return the first field that fails its check instead of panicking, so a bad request becomes an error the caller can answer
- Keep the infallible conversion for a DTO with no checked field, because a `Result` that cannot fail makes every caller handle nothing
```

## Full-message bodies

Keep each summary and bullet on one physical line. Do not hard-wrap the body; there is no body character
limit and GitHub wraps text to fit the display.

```
feat(typecast): reject an unknown option when the crate is built

A misspelled option on a DTO declaration was accepted and silently ignored, so a developer who meant to rename a field kept the original name and never learned why.

- Reject an unknown option at the tokens that spell it, naming the option and the ones that exist
- Reject a value of the wrong kind the same way, so an option is either applied or refused, never dropped
- Leave the defaults of known options untouched, so existing declarations build as before
```

```
docs(code): let an error-handling task load the error conventions alone

The error conventions lived inside the module-layout code rule, so an agent that needed them also loaded unrelated layout conventions against a fixed context budget.

- Give errors their own code rule, which `/code-rules` loads on its own
- Leave the module document to layout and visibility, so neither answers questions about the other
- Cross-link both, so arriving at either one still leads to the convention actually wanted
```

```
chore(deps): bump thiserror floor to 2.0.12
```
