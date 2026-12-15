# Test cases: Module 06, TA dashboard

Status: Draft
Fake clock: 2026-12-15 10:42.

| ID | Given | When | Then | Type |
|---|---|---|---|---|
| TC-06.1 | Sample data | Open `#/ta` | Cards: 5 / 1 / 0 / 0 / 0 / 0 | Unit |
| TC-06.2 | Sample data | Look at the table | 7 headers: Interviewer Name, Candidate Name, Scheduled Start, Scheduled End, Actual Arrival, Interview Status, Actions | Unit |
| TC-06.3 | int-2 Scheduled | Look at the row | "Not arrived"; all three actions disabled; tooltip "Waiting for Security check-in" | Unit |
| TC-06.4 | int-1 Present | Click Mark In Progress | Badge In Progress; In Progress card = 1; toast | Unit |
| TC-06.5 | int-1 InProgress, Security tab open | Mark In Progress happened | Security tab shows In Progress within 1 s | E2E |
| TC-06.6 | int-1 InProgress | Click Mark Completed | Completed; Completed card = 1; Exit Pending = 1 | Unit |
| TC-06.7 | int-1 Extended | Click Mark Completed | Completed; Extended card goes down by 1 | Unit |
| TC-06.8 | int-1 Completed | Security checks out in the other tab | Exit Pending = 0; Completed still 1; badge Exited | E2E |
| TC-06.9 | int-1 Completed | Look at the row | All three actions disabled | Unit |
| TC-06.10 | int-1 InProgress, end 10:30, clock 10:42 | Look at the row | "Overdue by 12 min" in orange | Unit |
| TC-06.11 | int-1 Extended to 11:00, clock 10:42 | Look at the row | No overdue hint; end cell "~~10:30 AM~~ 11:00 AM" | Unit |
| TC-06.12 | Mixed statuses (P, IP, Ext, C, Exited) | Open the page | Cards 5 / 4 / 1 / 1 / 2 / 1 (same as TC-02.17) | Unit |
| TC-06.13 | Mixed statuses | Click the "Extended" chip | Only the Extended row; chip count 1 | Unit |
| TC-06.14 | Sample data | Check in int-2 in the Security tab | Activity log's top entry: "… Security · Marcus Daniel checked in" | E2E |
| TC-06.15 | 12 activity entries | Look at the log | 10 shown, newest first | Unit |
| TC-06.16 | Widths 1440 / 1024 / 375 | Look at the cards | 6 / 3 / 2 per row | E2E (visual) |
| TC-06.17 | **Full journey** (requirement §8) | Security: check in int-2 → TA: start → Security: check out (guard) → TA: extend +30 → TA: complete → Security: check out | Each step shows on both tabs; final status Exited with exit time; Exit Pending back to 0 | E2E |
