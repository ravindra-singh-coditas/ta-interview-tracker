# Tasks: Module 04, Security dashboard

Status: Draft
Plan: [plan.md](plan.md) · Status values: `Todo` · `In Progress` · `In Review` · `Done` · `Blocked`

| ID | Task | Depends on | Check (test cases) | Status |
|---|---|---|---|---|
| T-04.1 | Security table: 6 columns, summary strip, `ScheduledTime` with extended end | T-03.2, T-02.4 | TC-04.1, TC-04.2, TC-04.13 | Todo |
| T-04.2 | Check In action + toast | T-04.1, T-03.3 | TC-04.3, TC-04.4, TC-04.18 | Todo |
| T-04.3 | Check Out: confirm (Completed) + guard modal + Notify TA (`logActivity`) | T-04.1 | TC-04.5 to TC-04.12 | Todo |
| T-04.4 | Search + empty state + mobile table | T-04.1 | TC-04.14 to TC-04.17 | Todo |

## Task details

**T-04.1**: Seed the store with a mix of statuses in the tests, not only the sample data, so the Extended and Exited rows are covered.

**T-04.3**: Write the three guard cases (Present / In Progress / Extended) as one parameterised test.
