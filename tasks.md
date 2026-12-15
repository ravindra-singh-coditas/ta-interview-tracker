# Tasks: TA Interview Tracker

Status: Draft
Each task is small enough for one agent session and one PR. Work in ID order, unless two tasks don't depend on each other.

Status values: `Todo` · `In Progress` · `In Review` · `Done` · `Blocked`

## P0: Approve docs

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-00.1 | Answer the open questions Q1–Q6 in requirement.md and update the specs if any answer changes | – | Product owner sign-off | Todo |
| T-00.2 | Review and approve requirement.md | T-00.1 | Status: Approved | Todo |
| T-00.3 | Review and approve the design system + every design.html | T-00.2 | Designer sign-off | Todo |
| T-00.4 | Review and approve every spec.md + test-cases.md | T-00.2 | Tech lead + QA sign-off | Todo |
| T-00.5 | Approve plan.md + tasks.md | T-00.3, T-00.4 | Tech lead sign-off | Todo |

## P1: Foundation

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-01.1 | Set up Vite + React + TS (strict), ESLint, Prettier, folder layout | T-00.5 | TC-01.1, TC-01.4 | Todo |
| T-01.2 | Add Vitest + RTL + Playwright with smoke tests | T-01.1 | TC-01.2, TC-01.3 | Todo |
| T-01.3 | GitHub Actions CI: lint → unit → build → e2e | T-01.2 | TC-01.5 | Todo |
| T-01.4 | Import tokens.css; build Badge, Button, Modal, Toast, StatCard, PersonCell | T-01.1 | TC-01.6 to TC-01.10 | Todo |
| T-02.1 | Types + `lib/time.ts` (12-hour format, today-based ISO helpers) | T-01.1 | Unit tests for the formatters | Todo |
| T-02.2 | `seed.ts`: 5 sample records built from today's date | T-02.1 | TC-02.16 | Todo |
| T-02.3 | `transitions.ts`: pure transition functions + `canCheckOut` | T-02.1 | TC-02.1 to TC-02.15 | Todo |
| T-02.4 | Zustand store: actions, activity log (max 50), selectors, counts | T-02.2, T-02.3 | TC-02.16 to TC-02.18, TC-02.26, TC-02.27 | Todo |
| T-02.5 | Persistence: key, version, day check, corrupt fallback, full-storage handling | T-02.4 | TC-02.22 to TC-02.25 | Todo |
| T-02.6 | Sync between tabs via the `storage` event | T-02.5 | TC-02.19 to TC-02.21 | Todo |

## P2: Shell

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-03.1 | Hash routes, redirect, tab title | T-01.4 | TC-03.1 to TC-03.4 | Todo |
| T-03.2 | Sidebar + top bar + live clock + date | T-03.1 | TC-03.5, TC-03.6 | Todo |
| T-03.3 | Toast queue + `useToast` | T-01.4 | TC-03.12, TC-03.13 | Todo |
| T-03.4 | Reset demo data with a confirm modal | T-03.2, T-03.3, T-02.6 | TC-03.7 to TC-03.9 | Todo |
| T-03.5 | Responsive drawer (≤ 800 px) | T-03.2 | TC-03.10, TC-03.11, TC-03.14 | Todo |

## P3: Dashboards (04 and 06 can be built in parallel)

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-04.1 | Security table: 6 columns, summary strip, extended end display | T-03.2, T-02.4 | TC-04.1, TC-04.2, TC-04.13 | Todo |
| T-04.2 | Check In action + toast | T-04.1, T-03.3 | TC-04.3, TC-04.4, TC-04.18 | Todo |
| T-04.3 | Check Out: confirm (Completed) + guard modal + Notify TA | T-04.1 | TC-04.5 to TC-04.12 | Todo |
| T-04.4 | Search + empty state + mobile table | T-04.1 | TC-04.14 to TC-04.17 | Todo |
| T-06.1 | TA count cards (6) + Exit Pending hint | T-03.2, T-02.4 | TC-06.1, TC-06.12, TC-06.16 | Todo |
| T-06.2 | TA table: 7 columns + rules for which buttons are enabled | T-06.1 | TC-06.2, TC-06.3, TC-06.9 | Todo |
| T-06.3 | Mark In Progress / Mark Completed + toasts | T-06.2, T-03.3 | TC-06.4 to TC-06.8 | Todo |
| T-06.4 | Overdue hint | T-06.2 | TC-06.10, TC-06.11 | Todo |
| T-06.5 | Filter chips | T-06.2 | TC-06.13 | Todo |
| T-06.6 | Activity log (last 10) | T-06.2 | TC-06.14, TC-06.15 | Todo |

## P4: Popups (05 and 07 can be built in parallel)

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-05.1 | `compressImage` (pure function) | T-01.1 | TC-05.10, TC-05.11 | Todo |
| T-05.2 | Photo modal: Upload tab + validation + preview | T-04.1, T-05.1 | TC-05.1, TC-05.7 to TC-05.9 | Todo |
| T-05.3 | Photo modal: Camera tab + fallback + always stop the stream | T-05.2 | TC-05.2 to TC-05.6 | Todo |
| T-05.4 | Save / remove photo; avatar in both tables; Exited rule | T-05.2 | TC-05.12 to TC-05.14 | Todo |
| T-05.5 | Manual camera check on real devices | T-05.3 | TC-05.15 | Todo |
| T-07.1 | Extend popup UI: current end, quick picks, time field, reason, preview | T-06.2 | TC-07.1 to TC-07.3, TC-07.13 | Todo |
| T-07.2 | Validation + accessibility | T-07.1 | TC-07.4 to TC-07.6, TC-07.15 | Todo |
| T-07.3 | Save, cancel, keyboard handling, extend again | T-07.2 | TC-07.7 to TC-07.12, TC-07.14 | Todo |

## P5: Journey and polish

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-08.1 | Full journey E2E with two tabs | all P3, P4 | TC-06.17 | Todo |
| T-08.2 | Visual snapshots at 1440 / 1024 / 768 / 375 | T-08.1 | TC-03.14, TC-06.16 | Todo |
| T-08.3 | Accessibility pass (Lighthouse, keyboard only) | T-08.1 | Score ≥ 95 | Todo |
| T-08.4 | Unslop review of the whole codebase | T-08.1 | Checklist in AIDLC.md | Todo |

## P6: Deploy

| ID | Task | Depends on | Check | Status |
|---|---|---|---|---|
| T-09.1 | GitHub Pages deploy workflow from `main` | T-08.4 | Live https URL | Todo |
| T-09.2 | Demo rehearsal: 3-minute journey on the live URL, laptop + phone | T-09.1 | Requirement §8 done in under 3 min | Todo |
