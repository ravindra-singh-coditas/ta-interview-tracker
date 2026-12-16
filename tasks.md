# Tasks: TA Interview Tracker (overall)

Status: Draft

Each module's own tasks live in that module's `tasks.md`. This file holds:
1. The tasks that span every module (P0 approvals, P5 journey and polish, P6 deploy)
2. An index of the module task lists, in build order

Each task is small enough for one agent session and one PR.
Status values: `Todo` · `In Progress` · `In Review` · `Done` · `Blocked`

## P0: Approve docs

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-00.1 | Fill in `[Answer]:` for Q1–Q6 in requirement.md §9; update the affected specs and traceability.md if any answer differs from the proposal | – | Product owner sign-off | Todo |
| T-00.2 | Review and approve requirement.md | T-00.1 | Status: Approved | Todo |
| T-00.3 | Review and approve the design system + every design.html | T-00.2 | Designer sign-off | Todo |
| T-00.4 | Review and approve every spec.md + test-cases.md | T-00.2 | Tech lead + QA sign-off | Todo |
| T-00.5 | Approve the overall plan.md + tasks.md, every module's plan.md + tasks.md, traceability.md, and ADRs 0001–0005 (Proposed → Accepted) | T-00.3, T-00.4 | Tech lead sign-off | Todo |

## P1–P4: Module tasks

| Phase | Module | Task list | Task IDs | Count |
|---|---|---|---|---|
| P1 | 01 Setup codebase | [modules/01-setup-codebase/tasks.md](modules/01-setup-codebase/tasks.md) | T-01.1 to T-01.5 | 5 |
| P1 | 02 Shared state | [modules/02-shared-state/tasks.md](modules/02-shared-state/tasks.md) | T-02.1 to T-02.6 | 6 |
| P2 | 03 App shell | [modules/03-app-shell/tasks.md](modules/03-app-shell/tasks.md) | T-03.1 to T-03.5 | 5 |
| P3 | 04 Security dashboard | [modules/04-security-dashboard/tasks.md](modules/04-security-dashboard/tasks.md) | T-04.1 to T-04.4 | 4 |
| P3 | 06 TA dashboard | [modules/06-ta-dashboard/tasks.md](modules/06-ta-dashboard/tasks.md) | T-06.1 to T-06.6 | 6 |
| P4 | 05 Photo capture | [modules/05-photo-capture/tasks.md](modules/05-photo-capture/tasks.md) | T-05.1 to T-05.5 | 5 |
| P4 | 07 Extend interview | [modules/07-extend-interview/tasks.md](modules/07-extend-interview/tasks.md) | T-07.1 to T-07.3 | 3 |

In P3, modules 04 and 06 can be built at the same time. So can 05 and 07 in P4.

## P5: Journey and polish

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-08.1 | Full journey E2E with two tabs | All P3 and P4 tasks | TC-06.17 | Todo |
| T-08.2 | Visual snapshots at 1440 / 1024 / 768 / 375 | T-08.1 | TC-03.14, TC-06.16 | Todo |
| T-08.3 | Accessibility pass (Lighthouse, keyboard only) | T-08.1 | Score ≥ 95 | Todo |
| T-08.4 | Unslop review of the whole codebase | T-08.1 | Checklist in AIDLC.md and BEST-PRACTICES.md | Todo |

## P6: Deploy

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-09.1 | GitHub Pages deploy workflow from `main` | T-08.4 | Live https URL | Todo |
| T-09.2 | Demo rehearsal: 3-minute journey on the live URL, laptop + phone | T-09.1 | Requirement §8 done in under 3 min | Todo |
| T-09.3 | Terraform in `infra/`: import the repo; branch protection, Pages, `production` environment, labels | T-09.1 | `terraform plan` shows no drift; a direct push to `main` is rejected | Todo |
| T-09.4 | Release `v1.0.0`: merge the release-please PR; tag + GitHub Release + CHANGELOG | T-09.2 | Tag `v1.0.0` exists; the version shows in the app | Todo |
