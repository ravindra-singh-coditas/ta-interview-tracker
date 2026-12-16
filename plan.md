# Plan: TA Interview Tracker

Status: Draft
Inputs: [requirement.md](requirement.md), [design-system/](design-system/), and every module's `spec.md`, `test-cases.md`, `design.html` and `plan.md`

This is the **overall** plan: phases, the order modules are built in, and cross-module risks. How each module is built (build order, files, decisions) is in that module's own `plan.md`:

| Module | Plan | Tasks |
|---|---|---|
| 01 Setup codebase | [plan](modules/01-setup-codebase/plan.md) | [tasks](modules/01-setup-codebase/tasks.md) |
| 02 Shared state | [plan](modules/02-shared-state/plan.md) | [tasks](modules/02-shared-state/tasks.md) |
| 03 App shell | [plan](modules/03-app-shell/plan.md) | [tasks](modules/03-app-shell/tasks.md) |
| 04 Security dashboard | [plan](modules/04-security-dashboard/plan.md) | [tasks](modules/04-security-dashboard/tasks.md) |
| 05 Photo capture | [plan](modules/05-photo-capture/plan.md) | [tasks](modules/05-photo-capture/tasks.md) |
| 06 TA dashboard | [plan](modules/06-ta-dashboard/plan.md) | [tasks](modules/06-ta-dashboard/tasks.md) |
| 07 Extend interview | [plan](modules/07-extend-interview/plan.md) | [tasks](modules/07-extend-interview/tasks.md) |

## Approach

Build from the bottom up: **scaffold → store → shell → screens → popups**. The store (module 02) holds every status rule, so the screens stay thin and the rules are tested in one place. Each phase ends with a demo-able build and green CI.

## Dependency graph

```
01 Setup ──▶ 02 Shared state ──▶ 03 App shell ──┬──▶ 04 Security ──▶ 05 Photo
                                                 └──▶ 06 TA ─────────▶ 07 Extend
```

Once 03 is merged, 04 and 06 can be built in parallel. So can 05 and 07.

## Phases

| Phase | Modules | What's done at the end | Exit check |
|---|---|---|---|
| **P0: Approve docs** | all | requirement, specs, tests, designs, plan and tasks are Approved; open questions Q1–Q6 answered | Sign-off in the PR |
| **P1: Foundation** | 01, 02 | App builds; store with every transition, persistence, sync between tabs, sample data | TC-01.*, TC-02.* green |
| **P2: Shell** | 03 | Sidebar, routes, clock, reset, toasts, responsive drawer | TC-03.* green |
| **P3: Dashboards** | 04, 06 | Security table + Check In/Out + guard; TA cards + table + start/complete + activity | TC-04.*, TC-06.* (except 06.17) green |
| **P4: Popups** | 05, 07 | Photo capture/upload; Extend popup | TC-05.*, TC-07.* green; TC-05.15 checked by hand |
| **P5: Journey and polish** | all | Full journey E2E, visual snapshots, accessibility pass, unslop review | TC-06.17 green; Lighthouse a11y ≥ 95 |
| **P6: Deploy** | 01 | GitHub Pages deploy from `main` | Live URL; demo rehearsal done |

## Estimates (AI-assisted, one developer)

| Phase | Effort |
|---|---|
| P0 | 0.5 day of review |
| P1 | 0.5 day |
| P2 | 0.25 day |
| P3 | 0.75 day |
| P4 | 0.5 day |
| P5 | 0.5 day |
| P6 | 0.1 day |
| **Total** | **about 3 days** |

## How we run each task (AIDLC)

1. Pick the next task, from a module's `tasks.md` (see the index in [tasks.md](tasks.md)), whose dependencies are all Done.
2. Start a fresh agent session (Sonnet 5.5, medium effort), loading only the files listed in [CLAUDE.md](CLAUDE.md).
3. Write the tests for the task's TC IDs first. Then write the code. Then make the tests pass.
4. Open a PR for that one task. A person reviews it with the unslop checklist in [AIDLC.md](AIDLC.md).
5. Merge, and mark the task Done in the module's `tasks.md`.

## Risks

| Risk | Impact | What we do about it |
|---|---|---|
| The camera is blocked on the demo URL (not https, or inside an iframe) | Photo demo fails | Upload fallback (05); deploy to https on Pages; rehearse on the real device |
| `localStorage` fills up with photos | State stops saving | Compress to 320 px JPEG (about 30 KB each); handle the full-storage error (02) |
| The `storage` event doesn't fire in the same tab | Looks unsynced | It only needs to fire for *other* tabs; the same tab updates through the store |
| Sample data from yesterday looks stale in the demo | Confusing demo | Data is rebuilt each day (02) |
| Scope creep (auth, notifications) | Delay | Out of scope in the requirements; reviewers reject it |
| AI context grows too large over a long session | Worse output | One task per session; stay under 50% of the context window |

## Definition of done (every task)

- Its TC IDs are automated (or written up as manual checks) and passing
- Lint, types and build are clean
- Matches `design.html`, using tokens only
- Reviewed with the unslop checklist
- The module's `tasks.md` updated
