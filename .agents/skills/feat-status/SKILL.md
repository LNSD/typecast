---
name: feat-status
description: Report the maturity each feat doc declares. Use when asked about project status, feature readiness, which features are stable, experimental, unstable or in development, or which feat docs are missing a status field.
compatibility: Requires the feat doc corpus in docs/feat/ and a python3 interpreter on PATH. The report script reads only - no task runner, container, network access or credentials are involved.
allowed-tools: Bash(python3 .agents/skills/feat-status/report.py)
---

# Feature Status Skill

This skill generates status reports for this repository's features based on their maturity level. It reads
the `maturity` field from feat doc frontmatter and organizes features by maturity. The optional `status` field
is the lifecycle of the document, not of the feature, and is not reported.

## When to Use This Skill

Reports the maturity **declared** in each feat doc's frontmatter. It does not read code, so a feature
documented as `stable` and never implemented still reports `stable`; to check whether the code matches the
feat doc, use `/feat-validate`.

Use this skill when:
- User asks "What's the project status?"
- User asks "What features are stable/experimental/development?"
- User wants to know "What features are ready for production?"
- User asks "Which features are mature vs experimental?"
- User requests "Show feature maturity levels"
- User asks "What features need documentation updates?" (features with unknown status)
- Auditing features to find missing `maturity` fields

## How Feature Status Works

The skill:

1. **Parses frontmatter**: Extracts `maturity` field from all `docs/feat/*.md` files
2. **Groups by maturity**: Organizes features by status level
3. **Generates report**: Creates formatted tables grouped by status with feature details

## Available Commands

### Status Report Command

```bash
python3 .agents/skills/feat-status/report.py
```

Generates a comprehensive status report with:
- Features grouped by maturity level (`stable`, `experimental`, `unstable`, `development`, `unknown`)
- Unicode tables showing name, type, and description for each feature
- Summary counts by status

**Output Format**:
```
Feature Status Report
================================================================================

stable (3)
┌───────────────────┬─────────┬──────────────────────────────────────────────────────┐
│ Name              │ Type    │ Description                                          │
├───────────────────┼─────────┼──────────────────────────────────────────────────────┤
│ conversion        │ meta    │ The conversions generated between a type and its DTO │
│ dto-fields        │ feature │ Which fields a generated type carries                │
│ dto-fields-rename │ feature │ A field named differently from its source            │
└───────────────────┴─────────┴──────────────────────────────────────────────────────┘

experimental (2)
┌─────────────────────┬───────────┬───────────────────────────────────────────────┐
│ Name                │ Type      │ Description                                   │
├─────────────────────┼───────────┼───────────────────────────────────────────────┤
│ conversion-fallible │ feature   │ Conversions that can reject a value           │
│ expansion           │ component │ How a declaration becomes the generated items │
└─────────────────────┴───────────┴───────────────────────────────────────────────┘

Summary: 3 stable, 2 experimental (5 total)
```

The names in the sample are illustrative; they are not features typecast has.

**Use this when**: You need an overview of feature maturity across the project.

### When There Is Nothing to Report

Until `docs/feat/` holds its first feat doc the script has two quiet ways of saying there is nothing to
report. Report the answer and stop: neither is a broken script, and neither is worth a retry.

| The script prints | What it means |
|---|---|
| `Error: Features directory not found at <path>`, exit 1 | `docs/feat/` does not exist yet - no feature has been documented |
| `No feature documents found.`, exit 0 | The directory exists but holds no document with frontmatter |

## Query Matching

### Status-Related Queries

The skill should be invoked for queries about:

- **Project status**: "What's the status of the project?", "Show me project health"
- **Maturity levels**: "What features are stable?", "Which features are experimental?"
- **Production readiness**: "What features are ready for production?", "What can I use in prod?"
- **Development progress**: "What features are still in development?", "What's being worked on?"
- **Documentation audits**: "What features are missing status?", "Which features need updates?"

### Not Status Queries

Do NOT use this skill for:
- "How does feature X work?" -> Use `/feat-discovery`
- "What features are available?" -> Use `/feat-discovery`
- "Check feat doc format" -> Use `/docs-rules-check`
- "Does the code do what the doc says?" -> Use `/feat-validate`

## Notes

### Status Field Values

The `maturity` field in feature frontmatter should be one of:
- `stable` - Production-ready, well-tested, documented
- `experimental` - Usable but may change, feedback welcome
- `unstable` - API may change significantly, use with caution
- `development` - Under active development, not for production
- Missing/unknown - Flagged in report with ⚠ marker

### When to Load Full Feat Docs

After running the status report, if user wants details about specific features:
1. Note which features the user is interested in
2. Use `/feat-discovery` to load full documentation for those features

## Example Workflows

### Example 1: User Asks About Project Status

**Query**: "What's the overall status of the project?"

1. Run `python3 .agents/skills/feat-status/report.py`
2. Review the generated report
3. Summarize findings: X stable features, Y experimental, Z in development
4. Highlight any features with unknown status that need attention

### Example 2: User Asks About Production Readiness

**Query**: "Which features are ready for production?"

1. Run the status report
2. Extract and list features marked as `stable`
3. If user wants details, use `/feat-discovery` to load specific stable features

### Example 3: User Audits Documentation

**Query**: "What features are missing status information?"

1. Run the status report
2. Look for features grouped under "⚠ unknown"
3. List features that need `maturity` field added to frontmatter
4. Suggest updating those feat docs

### Example 4: User Filters by Maturity Level

**Query**: "Show me all experimental features"

1. Run the status report
2. Extract features from the "experimental" section
3. Present the list with descriptions
4. If user wants more details, use `/feat-discovery` to load specific feat docs

## Common Mistakes to Avoid

### Anti-patterns

| Mistake | Why It's Wrong | Do This Instead |
|---------|----------------|-----------------|
| Manually list features by status | List becomes stale | Always run report.py |
| Guess status from feature name | Inaccurate | Read actual `maturity` field |
| Skip unknown status features | Missing metadata | Highlight for updates |
| Load all feat docs for status | Bloats context | Use report for overview only |
| Read a declared `stable` as working code | The script never opens a source file | Say the status is declared, not verified |

### Best Practices

- Run the report script to get current status
- Use report for overview, `/feat-discovery` for details
- Flag features with unknown status for documentation updates
- Present status grouped by maturity level for clarity

## Next Steps

After generating a status report:

1. **Present findings** - Summarize status distribution to user
2. **Identify actions** - Note features needing status updates
3. **Provide details** - Use `/feat-discovery` if user wants specifics
4. **Suggest improvements** - Recommend adding status to unknown features

## Script Note

`report.py` is a standalone script in this repository: a plain `python3` script, needing nothing
outside the standard library, that carries its own frontmatter parser and its own table renderer. Invoke it
exactly as written above.
