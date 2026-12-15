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

## Order the files are created

Each file is written only after the one before it has been reviewed and approved. Read them in the same order.

| Step | File | What it adds | Built from |
|---|---|---|---|
| 1 | [requirement.md](requirement.md) | What to build and why: users, features, statuses, scope, open questions | The original idea / business need |
| 2 | [AIDLC.md](AIDLC.md) + [CLAUDE.md](CLAUDE.md) | How we work: review gates, context rules, rules for AI agents | requirement.md |
| 3 | `modules/` folders | Splits the requirements into 7 modules (01–07) | requirement.md |
| 4 | `modules/NN-*/spec.md` | Exact behaviour, rules and acceptance criteria for each module | requirement.md |
| 5 | `modules/NN-*/test-cases.md` | Test cases for every acceptance criterion, written before any code | spec.md |
| 6 | [design-system/](design-system/) (`design-system.md`, `tokens.css`, `layout.html`) | Colours, type, components and the shared page layout | requirement.md (look and feel) |
| 7 | `modules/NN-*/design.html` | What each module's screen looks like, using the design system | spec.md + design system |
| 8 | [plan.md](plan.md) | Build phases, dependency order, risks, estimates | All specs, test cases and designs |
| 9 | [tasks.md](tasks.md) | Small tasks with IDs, each linked to its test cases | plan.md |
| 10 | `src/` (code) | The app, built one task at a time | tasks.md + the task's module docs |

Within each module, the files go in this order:

```
spec.md  →  test-cases.md  →  design.html
```

Modules are specced in number order (01 → 07), because later modules depend on earlier ones (see [plan.md](plan.md)).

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
