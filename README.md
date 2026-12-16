# TA Interview Tracker

A small web app that follows an interviewer through a visit to the office, from arriving at security to leaving after the interview. Security and Talent Acquisition (TA) each have a dashboard, and both work from the same state.

> **Status: Planning (AIDLC).** This repo has no application code yet. Code starts only after the documents below have been reviewed and approved.

## How this repo is built: AIDLC

We follow the AI Development Lifecycle (AIDLC): **review and plan heavily, then build.** Each step produces a document, a person reviews it, and only then does the next step start.

```
requirement.md                         ← BA: what and why
   │
   ▼
design-system/  (tokens.css + layout.html + design-system.md)
   │
   ▼
modules/NN-<name>/                     ← one folder per module
   ├── spec.md          (behaviour, rules, acceptance criteria)
   ├── test-cases.md    (written before code)
   ├── design.html      (screen built with the design system)
   ├── plan.md          (how this module is built: order, files, decisions, risks)
   └── tasks.md         (this module's tasks, each linked to test cases)
   │
   ▼
plan.md   → overall phases and the order modules are built in
tasks.md  → approval, journey and deploy tasks + index of module task lists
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
| 2 | [AIDLC.md](AIDLC.md), [CLAUDE.md](CLAUDE.md), [BEST-PRACTICES.md](BEST-PRACTICES.md), [best-practices/](best-practices/README.md), [CONTRIBUTING.md](CONTRIBUTING.md) | How we work: review gates, context rules, rules for AI agents, engineering best practices | requirement.md |
| 3 | [design-system/](design-system/) (`design-system.md`, `tokens.css`, `layout.html`) | Colours, type, components and the shared page layout | requirement.md (look and feel) |
| 4 | `modules/` folders | Splits the requirements into 7 modules (01–07) | requirement.md |
| 5 | `modules/NN-*/spec.md` | Exact behaviour, rules and acceptance criteria for the module | requirement.md |
| 6 | `modules/NN-*/test-cases.md` | Test cases for every acceptance criterion, written before any code | spec.md |
| 7 | `modules/NN-*/design.html` | What the module's screen looks like, using the design system | spec.md + design system |
| 8 | `modules/NN-*/plan.md` | How the module is built: build order, files, decisions, risks, done-when | spec.md + test-cases.md + design.html |
| 9 | `modules/NN-*/tasks.md` | The module's tasks with IDs, dependencies, and the test cases each one must pass | the module's plan.md |
| 10 | [plan.md](plan.md) | Overall phases, the order modules are built in, risks, estimates | Every module's plan.md |
| 11 | [tasks.md](tasks.md) | Approval tasks (P0), journey/polish (P5), deploy (P6), and an index of module task lists | Every module's tasks.md |
| 12 | [traceability.md](traceability.md) | Links each requirement → AC → test case → task; shows gaps | Every spec, test-cases and tasks file |
| 13 | [docs/adr/](docs/adr/README.md) | Why each big decision was made (storage, stack, hosting, photos, process) | Specs and plans |
| 14 | `src/` (code) | The app, built one task at a time | One task from a module's tasks.md + that module's docs |

Within each module, the files go in this order:

```
spec.md  →  test-cases.md  →  design.html  →  plan.md  →  tasks.md
```

Modules are specced in number order (01 → 07), because later modules depend on earlier ones (see [plan.md](plan.md)).

## Where to find things

| File | What it holds |
|---|---|
| [requirement.md](requirement.md) | Business requirements, users, scope, open questions |
| [AIDLC.md](AIDLC.md) | The process, review gates, context rules for agents |
| [CLAUDE.md](CLAUDE.md) | Rules for AI agents that work in this repo |
| [design-system/](design-system/) | Colours, type, components, and the shared page layout |
| [modules/](modules/) | One folder per module: spec, test cases, design, plan, tasks |
| [BEST-PRACTICES.md](BEST-PRACTICES.md) | Best practices for each AIDLC step and for working with AI agents |
| [best-practices/](best-practices/README.md) | One guide per topic: git, code style, unit tests, Playwright, CI/CD, IaC, versioning, security, accessibility, docs |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to set up, pick a task, and open a PR |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version (Semantic Versioning) |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability |
| [LICENSE](LICENSE) | MIT licence |
| [.github/CODEOWNERS](.github/CODEOWNERS) | Who must review changes to each part of the repo |
| [docs/aidlc-comparison.md](docs/aidlc-comparison.md) | How this repo's AIDLC compares with AWS AI-DLC Workflows |
| [plan.md](plan.md) | Overall phases and the order modules are built in |
| [tasks.md](tasks.md) | Cross-module tasks + index of each module's tasks.md |
| [traceability.md](traceability.md) | Requirement → acceptance criterion → test case → task matrix |
| [docs/adr/](docs/adr/README.md) | Architecture Decision Records |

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
