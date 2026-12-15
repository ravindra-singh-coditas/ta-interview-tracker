# TA Interview Tracker

A small web app that follows an interviewer through a visit to the office, from arriving at security to leaving after the interview. Security and Talent Acquisition (TA) each have a dashboard, and both work from the same state.

> **Status: Planning (AIDLC).** This repo has no application code yet. Code starts only after the documents below have been reviewed and approved.

## How this repo is built: AIDLC

We follow the AI Development Lifecycle (AIDLC): **review and plan heavily, then build.** Each step produces a document, a person reviews it, and only then does the next step start.

```
requirement.md                         ← BA: what and why
   │
   ▼
modules/NN-<name>/                     ← one folder per module
   ├── spec.md          (behaviour, rules, acceptance criteria)
   ├── test-cases.md    (written before code)
   └── design.html      (screen built with the design system)
   │
   ▼
design-system/  (tokens.css + layout.html + design-system.md)
   │
   ▼
plan.md   → build order, phases, dependencies
tasks.md  → small tasks with IDs, each one testable on its own
   │
   ▼
Code (Sonnet 5.5, medium effort) → Review → Deploy
```

The full process and its rules are in [AIDLC.md](AIDLC.md).

## Where to find things

| File | What it holds |
|---|---|
| [requirement.md](requirement.md) | Business requirements, users, scope, open questions |
| [AIDLC.md](AIDLC.md) | The process, review gates, context rules for agents |
| [CLAUDE.md](CLAUDE.md) | Rules for AI agents that work in this repo |
| [design-system/](design-system/) | Colours, type, components, and the shared page layout |
| [modules/](modules/) | One folder per module: spec, test cases, design |
| [plan.md](plan.md) | Build phases and the order modules are built in |
| [tasks.md](tasks.md) | Task list with IDs, dependencies, and how each is checked |

## Modules

| # | Module | Summary |
|---|---|---|
| 01 | [Setup codebase](modules/01-setup-codebase/spec.md) | Project scaffold, tooling, folder layout |
| 02 | [Shared state](modules/02-shared-state/spec.md) | One store, status rules, local storage, sync between tabs, sample data, reset |
| 03 | [App shell](modules/03-app-shell/spec.md) | Sidebar, routing, live clock, reset button, toasts, responsive layout |
| 04 | [Security dashboard](modules/04-security-dashboard/spec.md) | Today's list, Check In, Check Out with guard |
| 05 | [Photo capture](modules/05-photo-capture/spec.md) | Camera or upload, compress, attach to the interviewer |
| 06 | [TA dashboard](modules/06-ta-dashboard/spec.md) | Six counts, table, Mark In Progress, Mark Completed, activity log |
| 07 | [Extend interview](modules/07-extend-interview/spec.md) | Popup to set a later end time; status becomes Extended |

## Viewing the designs

Open any `design.html` or `design-system/layout.html` straight in a browser. They are static screens with no logic.
