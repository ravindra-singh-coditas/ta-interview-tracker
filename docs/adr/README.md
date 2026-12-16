# Architecture Decision Records (ADRs)

An ADR records one important decision: the context, what we decided, and what follows from it. ADRs are never edited after they're accepted. If a decision changes, write a new ADR that supersedes the old one, and set the old one's status to `Superseded by ADR-NNNN`.

Statuses: `Proposed` → `Accepted` (approved in T-00.5) · `Superseded` · `Rejected`

| ADR | Decision | Status |
|---|---|---|
| [0001](0001-aidlc-structure.md) | Follow a lightweight, MVP-like AIDLC in Markdown, not the AWS AI-DLC engine | Proposed |
| [0002](0002-localstorage-no-backend.md) | Keep all data in the browser's localStorage, with no backend | Proposed |
| [0003](0003-frontend-stack.md) | Vite + React + TypeScript + Zustand | Proposed |
| [0004](0004-hash-routing-github-pages.md) | Hash routing, hosted on GitHub Pages | Proposed |
| [0005](0005-photo-compression.md) | Compress photos to 320 px JPEG and store them as data URLs | Proposed |

## Template

Copy this into `NNNN-short-title.md`:

```markdown
# ADR NNNN: <decision in a few words>

Status: Proposed · Date: YYYY-MM-DD · Deciders: <names or roles>

## Context
What problem or force makes this decision necessary? Link the requirement IDs.

## Options considered
1. Option A: pros / cons
2. Option B: pros / cons

## Decision
What we chose, in one or two sentences.

## Consequences
+ What gets easier
- What gets harder, and what we accept

## Revisit when
The condition that should make us look at this again.
```
