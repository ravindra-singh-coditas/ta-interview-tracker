# Test cases: Module 02, Shared state

Status: Draft
Use a fake clock (`vi.useFakeTimers`, `vi.setSystemTime('2026-12-15T10:00:00')`) in all unit tests.

## Transitions

| ID | Given | When | Then | Type |
|---|---|---|---|---|
| TC-02.1 | int-2 is Scheduled | `checkIn('int-2')` | Status Present; `arrivalAt` = 10:00; activity entry "Marcus Daniel checked in" | Unit |
| TC-02.2 | int-1 is Present | `start('int-1')` | Status InProgress; `startedAt` set | Unit |
| TC-02.3 | int-1 is InProgress, end 10:30 | `extend('int-1', 11:00)` | Status Extended; `revisedEnd` 11:00; `scheduledEnd` still 10:30 | Unit |
| TC-02.4 | int-1 is Extended, revisedEnd 11:00 | `extend('int-1', 11:30)` | Still Extended; `revisedEnd` 11:30 (Q2) | Unit |
| TC-02.5 | int-1 is InProgress, end 10:30 | `extend('int-1', 10:30)` | `ok:false`, reason `END_NOT_LATER`; state unchanged | Unit |
| TC-02.6 | int-1 is Extended, revisedEnd 11:00 | `extend('int-1', 10:45)` | `ok:false`, `END_NOT_LATER` (compared with the revised end, not the original) | Unit |
| TC-02.7 | int-1 is InProgress | `complete('int-1')` | Completed; `completedAt` set | Unit |
| TC-02.8 | int-1 is Extended | `complete('int-1')` | Completed | Unit |
| TC-02.9 | int-1 is Completed | `checkOut('int-1')` | Exited; `exitAt` set | Unit |

## Transitions that must be rejected

| ID | Given status | When | Then | Type |
|---|---|---|---|---|
| TC-02.10 | Scheduled | `start` | `ok:false`; unchanged (Q3) | Unit |
| TC-02.11 | Present | `checkIn` again | `ok:false`; `arrivalAt` not overwritten | Unit |
| TC-02.12 | Present / InProgress / Extended | `checkOut` | `ok:false`; `canCheckOut` returns `'blocked'` (Q1) | Unit (3 cases) |
| TC-02.13 | Scheduled / Exited | `canCheckOut` | `'na'` | Unit |
| TC-02.14 | Present | `extend` or `complete` | `ok:false` | Unit |
| TC-02.15 | Exited | any action, including `setPhoto` | `ok:false` | Unit |

## Counts

| ID | Statuses of the 5 records | Expected `selectCounts` | Type |
|---|---|---|---|
| TC-02.16 | Sample data (1 Present, 4 Scheduled) | total 5, present 1, inProgress 0, extended 0, completed 0, exitPending 0 | Unit |
| TC-02.17 | Present, InProgress, Extended, Completed, Exited | total 5, present 4, inProgress 1, extended 1, completed 2, exitPending 1 | Unit |
| TC-02.18 | All Exited | total 5, present 0, completed 5, exitPending 0 | Unit |

## Persistence and sync

| ID | Scenario | Expected | Type |
|---|---|---|---|
| TC-02.19 | Check in int-2, then reload the page | int-2 is still Present with the same arrival time | E2E |
| TC-02.20 | Two tabs open. Tab A: check in int-2 | Tab B shows Present within 1 s, without a reload | E2E |
| TC-02.21 | Two tabs. Tab B (TA): extend int-1 | Tab A (Security) shows Extended and the new end time | E2E |
| TC-02.22 | `localStorage['ta-tracker:v1'] = 'not json'`, then load | Sample data loads; no error in the console | Unit |
| TC-02.23 | Saved state has `version: 0` | Sample data loads | Unit |
| TC-02.24 | Saved state is from yesterday | Sample data loads, with today's times | Unit |
| TC-02.25 | `setItem` throws `QuotaExceededError` | State in memory updates; toast "Storage full…" appears; no crash | Unit |
| TC-02.26 | Several actions taken, a photo set, then `reset()` | 5 sample records, int-1 Present, no photos, activity has 1 entry | Unit |
| TC-02.27 | 60 actions taken | Activity holds 50 entries, newest first | Unit |
