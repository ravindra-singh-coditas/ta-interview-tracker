# Traceability matrix

Status: Draft

This table links every requirement to the acceptance criteria (AC) that cover it, the test cases (TC) that prove it, and the tasks (T) that build it. Use it to answer two questions:

- **Is anything missing?** A requirement with no AC, an AC with no TC, or a TC with no task is a gap.
- **What does a change affect?** If FR-3.4 changes, this shows which specs, tests and tasks to update.

Update this file in the same PR as any change to a requirement, AC, TC or task.

## 1. Requirements → acceptance criteria

| Requirement | Summary | Module | Acceptance criteria |
|---|---|---|---|
| FR-1.1 | One shared state | 02 | AC-02.1, AC-02.2, AC-02.3 |
| FR-1.2 | Changes appear on the other dashboard at once, across tabs | 02 | AC-02.5 |
| FR-1.3 | Saved in localStorage, survives refresh | 02 | AC-02.4, AC-02.7, AC-02.8 |
| FR-1.4 | Reset demo data | 02, 03 | AC-02.6, AC-03.4 |
| FR-2.1 | Five realistic sample records | 02 | AC-02.6 |
| FR-2.2 | Sample times built from today's date | 02 | AC-02.6, AC-02.7 |
| FR-3.1 | Security table with 6 columns | 04 | AC-04.1, AC-04.8 |
| FR-3.2 | Check In → Present + arrival time | 02, 04 | AC-02.1, AC-04.2 |
| FR-3.3 | Photo via camera or upload | 05 | AC-05.1 to AC-05.6 |
| FR-3.4 | Check Out: Completed → Exited; In Progress/Extended → warning | 02, 04 | AC-02.2, AC-04.3, AC-04.4 |
| FR-4.1 | Six TA count cards | 02, 06 | AC-02.3, AC-06.1 |
| FR-4.2 | TA table with 7 columns | 06 | AC-06.2, AC-06.6, AC-06.9 |
| FR-4.3 | Mark In Progress / Extend / Mark Completed | 06 | AC-06.3, AC-06.4, AC-06.5 |
| FR-4.4 | Extend popup → Extended + new end time | 07 | AC-07.1 to AC-07.8 |
| FR-5.1 | Sidebar with two links | 03 | AC-03.1, AC-03.2 |
| FR-5.2 | Responsive layout | 03, 04, 06 | AC-03.5, AC-03.6, AC-04.7, AC-06.8 |
| NFR-1 | Navy/white corporate look, status colours | 01, 03 | AC-01.6, AC-01.7, AC-03.6 |
| NFR-2 | 360 px to 1440 px+ | 03, 04, 06 | AC-03.5, AC-03.6, AC-04.7, AC-06.8 |
| NFR-3 | Realistic 12-hour times | 03 | AC-03.3 (plus `lib/time.ts` tests in T-02.1) |
| NFR-4 | Photos compressed before saving | 05 | AC-05.3 |
| NFR-5 | Every button works; no placeholders | all | No single AC. Covered by the "buttons enabled/disabled" ACs (AC-04.6, AC-06.3) and the full journey test TC-06.17 |
| §5 | Status table and colours | 01, 02 | AC-01.7, AC-02.1, AC-02.2 |
| §8 | 3-minute demo journey | all | TC-06.17 (T-08.1) and the rehearsal (T-09.2) |

### Open questions → where each answer is used

| Question | Used in | Proved by |
|---|---|---|
| Q1 Check Out blocked when Present | spec 02 (`canCheckOut`), spec 04 | AC-04.4 · TC-02.12, TC-04.5 |
| Q2 Extend more than once | spec 02, spec 07 | AC-07.5 · TC-02.4, TC-07.10 |
| Q3 In Progress only after Check In | spec 02, spec 06 | AC-02.2 · TC-02.10, TC-06.3 |
| Q4 Security sees the new end time | spec 04 | AC-04.5 · TC-04.13 |
| Q5 Activity log | spec 02, spec 06 | AC-02.9, AC-06.7 · TC-02.27, TC-06.14 |
| Q6 Photo optional | spec 05 | TC-04.3 (check-in works without a photo) |

## 2. Acceptance criteria → test cases → tasks

### Module 01: Setup codebase

| AC | Test cases | Task |
|---|---|---|
| AC-01.1 | TC-01.1 | T-01.1 |
| AC-01.2 | TC-01.2 | T-01.2 |
| AC-01.3 | TC-01.3 | T-01.2 |
| AC-01.4 | TC-01.4 | T-01.1 |
| AC-01.5 | TC-01.5 | T-01.3 |
| AC-01.6 | TC-01.6 | T-01.4 |
| AC-01.7 | TC-01.7, TC-01.8, TC-01.9, TC-01.10 | T-01.4 |
| AC-01.8 | TC-01.11, TC-01.12 | T-01.5 |

### Module 02: Shared state

| AC | Test cases | Task |
|---|---|---|
| AC-02.1 | TC-02.1 to TC-02.9 | T-02.3 |
| AC-02.2 | TC-02.10 to TC-02.15 | T-02.3 |
| AC-02.3 | TC-02.16, TC-02.17, TC-02.18 | T-02.4 |
| AC-02.4 | TC-02.19 | T-02.6 |
| AC-02.5 | TC-02.20, TC-02.21 | T-02.6 |
| AC-02.6 | TC-02.16, TC-02.26 | T-02.2, T-02.4 |
| AC-02.7 | TC-02.22, TC-02.23, TC-02.24 | T-02.5 |
| AC-02.8 | TC-02.25 | T-02.5 |
| AC-02.9 | TC-02.27 | T-02.4 |

### Module 03: App shell

| AC | Test cases | Task |
|---|---|---|
| AC-03.1 | TC-03.1, TC-03.2, TC-03.4 | T-03.1 |
| AC-03.2 | TC-03.3 | T-03.1 |
| AC-03.3 | TC-03.5, TC-03.6 | T-03.2 |
| AC-03.4 | TC-03.7, TC-03.8, TC-03.9 | T-03.4 |
| AC-03.5 | TC-03.10, TC-03.11 | T-03.5 |
| AC-03.6 | TC-03.14 | T-03.5, T-08.2 |
| AC-03.7 | TC-03.12, TC-03.13 | T-03.3 |

### Module 04: Security dashboard

| AC | Test cases | Task |
|---|---|---|
| AC-04.1 | TC-04.1 | T-04.1 |
| AC-04.2 | TC-04.3, TC-04.4 | T-04.2 |
| AC-04.3 | TC-04.9, TC-04.10 | T-04.3 |
| AC-04.4 | TC-04.5, TC-04.6, TC-04.7, TC-04.8 | T-04.3 |
| AC-04.5 | TC-04.13 | T-04.1 |
| AC-04.6 | TC-04.2, TC-04.11, TC-04.12 | T-04.1, T-04.3 |
| AC-04.7 | TC-04.17 | T-04.4 |
| AC-04.8 | TC-04.14, TC-04.15, TC-04.16 | T-04.4 |
| AC-04.9 | TC-04.18 | T-04.2 |

### Module 05: Photo capture

| AC | Test cases | Task |
|---|---|---|
| AC-05.1 | TC-05.1, TC-05.2, TC-05.3, TC-05.15 | T-05.2, T-05.3, T-05.5 |
| AC-05.2 | TC-05.4, TC-05.5 | T-05.3 |
| AC-05.3 | TC-05.7 to TC-05.11 | T-05.1, T-05.2 |
| AC-05.4 | TC-05.6, TC-05.15 | T-05.3, T-05.5 |
| AC-05.5 | TC-05.14 | T-05.4 |
| AC-05.6 | TC-05.12, TC-05.13 | T-05.4 |

### Module 06: TA dashboard

| AC | Test cases | Task |
|---|---|---|
| AC-06.1 | TC-06.1, TC-06.12 | T-06.1 |
| AC-06.2 | TC-06.2 | T-06.2 |
| AC-06.3 | TC-06.3, TC-06.9, TC-07.14 | T-06.2 |
| AC-06.4 | TC-06.4, TC-06.5 | T-06.3 |
| AC-06.5 | TC-06.6, TC-06.7, TC-06.8 | T-06.3 |
| AC-06.6 | TC-06.13 | T-06.5 |
| AC-06.7 | TC-06.14, TC-06.15 | T-06.6 |
| AC-06.8 | TC-06.16 | T-06.1, T-08.2 |
| AC-06.9 | TC-06.10, TC-06.11 | T-06.4 |
| §8 journey | TC-06.17 | T-08.1 |

### Module 07: Extend interview

| AC | Test cases | Task |
|---|---|---|
| AC-07.1 | TC-07.1, TC-07.2 | T-07.1 |
| AC-07.2 | TC-07.3, TC-07.6 | T-07.1, T-07.2 |
| AC-07.3 | TC-07.4, TC-07.5 | T-07.2 |
| AC-07.4 | TC-07.7, TC-07.8, TC-07.9 | T-07.3 |
| AC-07.5 | TC-07.10 | T-07.3 |
| AC-07.6 | TC-07.11 | T-07.3 |
| AC-07.7 | TC-07.12, TC-07.15 | T-07.2, T-07.3 |
| AC-07.8 | TC-07.13 | T-07.1 |

## 3. Gaps found and how they were closed

Building this matrix on 2026-12-16 found the following gaps:

| Gap | Fix |
|---|---|
| 15 test cases had no acceptance criterion (storage full, activity cap, toasts, search, keyboard, photo remove/Exited, overdue hint, Enter to save, reason length, aria) | Added AC-02.8, AC-02.9, AC-03.7, AC-04.8, AC-04.9, AC-05.6, AC-06.9, AC-07.7, AC-07.8 to the specs |
| NFR-5 ("every button works") had no spec | Covered by the button ACs and the journey test (see table 1). Accepted as is |
| Q6 (photo optional) had no test of its own | TC-04.3 checks in an interviewer who has no photo |
| T-01.5 (repo hygiene) had no AC or TC | Added AC-01.8, TC-01.11 and TC-01.12 |

## Summary

| Item | Count | Without coverage |
|---|---|---|
| Requirements (FR + NFR) | 21 | 0 |
| Acceptance criteria | 56 | 0 |
| Test cases | 118 | 0 |
| Module tasks | 34 | 0 |
