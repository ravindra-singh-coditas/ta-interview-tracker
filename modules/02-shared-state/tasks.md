# Tasks: Module 02, Shared state

Status: Draft
Plan: [plan.md](plan.md) · Status values: `Todo` · `In Progress` · `In Review` · `Done` · `Blocked`

| ID | Task | Depends on | Check (test cases) | Status |
|---|---|---|---|---|
| T-02.1 | Types + `lib/time.ts` (12-hour format, today-based ISO helpers) | T-01.1 | Unit tests for the formatters | Todo |
| T-02.2 | `seed.ts`: `buildSeed(now)` with the 5 sample records built from today's date | T-02.1 | TC-02.16 | Todo |
| T-02.3 | `transitions.ts`: pure transition functions + `canCheckOut` | T-02.1 | TC-02.1 to TC-02.15 | Todo |
| T-02.4 | Zustand store: actions, activity log (max 50), selectors, counts | T-02.2, T-02.3 | TC-02.16 to TC-02.18, TC-02.26, TC-02.27 | Todo |
| T-02.5 | Persistence: key, version, day check, corrupt fallback, full-storage handling | T-02.4 | TC-02.22 to TC-02.25 | Todo |
| T-02.6 | Sync between tabs via the `storage` event | T-02.5 | TC-02.19 to TC-02.21 | Todo |

## Task details

**T-02.3**: Write the tests first, one per row of the status table in the spec, plus one per rejected transition. This is the most important task in the project. Review it carefully.

**T-02.5**: Test the fallback by writing bad values straight into `localStorage` before the store loads.

**T-02.6**: TC-02.20 and TC-02.21 are Playwright tests that open two pages in the same browser context.
