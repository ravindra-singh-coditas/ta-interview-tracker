# Tasks: Module 06, TA dashboard

Status: Draft
Plan: [plan.md](plan.md) · Status values: `Todo` · `In Progress` · `In Review` · `Done` · `Blocked`

| ID | Task | Depends on | Check (test cases) | Status |
|---|---|---|---|---|
| T-06.1 | TA count cards (6) + Exit Pending hint | T-03.2, T-02.4 | TC-06.1, TC-06.12, TC-06.16 | Todo |
| T-06.2 | TA table: 7 columns + rules for which buttons are enabled | T-06.1 | TC-06.2, TC-06.3, TC-06.9 | Todo |
| T-06.3 | Mark In Progress / Mark Completed + toasts | T-06.2, T-03.3 | TC-06.4 to TC-06.8 | Todo |
| T-06.4 | Overdue hint | T-06.2 | TC-06.10, TC-06.11 | Todo |
| T-06.5 | Filter chips | T-06.2 | TC-06.13 | Todo |
| T-06.6 | Activity log (last 10) | T-06.2 | TC-06.14, TC-06.15 | Todo |

## Task details

**T-06.2**: Test the enabled and disabled buttons as one table-driven test: for each of the 6 statuses, check all 3 buttons.

**T-06.3**: TC-06.5 and TC-06.8 need two tabs, so they're Playwright tests.
