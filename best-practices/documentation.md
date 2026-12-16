# Documentation

Status: Draft

## Docs as code

- Docs live **in the repo**, in Markdown, next to what they describe. Not in a wiki or chat that goes stale.
- Docs change **through PRs** and get reviewed like code.
- When behaviour changes, the **spec changes first** (AIDLC rule). A PR that changes behaviour without touching the spec gets sent back.
- Links between docs are relative (`../plan.md`), so they work on GitHub and locally. CI checks for broken links (`lychee` or `markdown-link-check`).
- Markdown is linted (`markdownlint`) so formatting stays consistent.

## What goes where

| Question | Where the answer lives |
|---|---|
| What are we building and why? | `requirement.md` |
| How should module X behave? | `modules/X/spec.md` |
| How do we know it works? | `modules/X/test-cases.md` |
| What does it look like? | `design-system/`, `modules/X/design.html` |
| How and in what order do we build it? | `plan.md`, `modules/X/plan.md` |
| What's left to do? | `tasks.md`, `modules/X/tasks.md` |
| Why did we choose this approach? | `docs/adr/` (see below) |
| What changed in each version? | `CHANGELOG.md` |
| How do I contribute? | `CONTRIBUTING.md` |
| How do I set it up and run it? | `README.md` |

## Architecture Decision Records (ADRs)

For a decision that's hard to undo or that people will ask "why?" about, write a short ADR in `docs/adr/NNNN-title.md`:

```markdown
# ADR 0001: Use localStorage instead of a backend

Status: Accepted · Date: 2026-12-16

## Context
Demo prototype; requirement §7 rules out a backend.

## Decision
Keep all state in localStorage; sync tabs with the storage event.

## Consequences
+ No server to run; works offline; deploys as static files.
- Data is per browser; ~5 MB limit; no real multi-user support.
```

ADRs are never edited after they're accepted. If the decision changes, write a new ADR that **supersedes** the old one.

This project's ADRs are in [docs/adr/](../docs/adr/README.md): the AIDLC structure, localStorage, the frontend stack, hash routing on GitHub Pages, and photo compression.

## Writing style

- Plain, short sentences. Write for a new team member, not for yourself.
- Use tables for rules and comparisons. Use lists for steps.
- Use IDs (`FR-3.2`, `AC-04.3`, `TC-02.5`, `T-04.3`) so documents can link to each other precisely.
- Every planning doc starts with `Status: Draft | In Review | Approved`.
- Use the same names as the code (`checkOut`, `effectiveEnd`).
- Use made-up example data only (see [security.md](security.md)).

## Code comments

- Comment **why**, not what.
- Public functions in `store/` and `lib/` get a one-line TSDoc summary.
- `TODO` comments must include a task or issue ID: `// TODO(T-06.4): …`. A TODO with no ID gets removed in review.
