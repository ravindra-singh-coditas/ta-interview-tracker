# Test cases: Module 04, Security dashboard

Status: Draft
Fake clock: 2026-12-15 10:42.

| ID | Given | When | Then | Type |
|---|---|---|---|---|
| TC-04.1 | Sample data | Open `#/security` | 5 rows, sorted by start; headers: Interviewer Name, Candidate Name, Scheduled Time, Arrival Time, Interview Status, Action | Unit |
| TC-04.2 | Sample data | Look at row int-1 | Badge Present; arrival 09:18 AM; Check In disabled; Check Out enabled | Unit |
| TC-04.3 | int-2 Scheduled | Click Check In | Badge Present; arrival 10:42 AM; toast "Marcus Daniel checked in at 10:42 AM" | Unit |
| TC-04.4 | int-2 Scheduled, TA tab open | Check In in the Security tab | TA tab: int-2 Present, Present count goes up by 1 | E2E |
| TC-04.5 | int-1 Present | Click Check Out | Guard modal "Interview not completed"; status stays Present | Unit |
| TC-04.6 | int-1 InProgress | Click Check Out | Guard modal mentions "In Progress" and the end time | Unit |
| TC-04.7 | int-1 Extended to 11:00 | Click Check Out | Guard modal mentions "Extended" and "ends 11:00 AM" | Unit |
| TC-04.8 | Guard open | Click Notify TA | Activity entry added; toast "TA notified"; status unchanged | Unit |
| TC-04.9 | int-1 Completed | Click Check Out, then Confirm | Exited; "Exit 10:42 AM" shown; row dimmed | Unit |
| TC-04.10 | int-1 Completed | Click Check Out, then Cancel | Still Completed | Unit |
| TC-04.11 | int-1 Exited | Look at the row | Check In, Photo and Check Out all disabled | Unit |
| TC-04.12 | int-2 Scheduled | Look at the row | Check Out disabled | Unit |
| TC-04.13 | TA extends int-1 to 11:00 in another tab | Look at the Security row | "09:30 AM – ~~10:30 AM~~ 11:00 AM", badge Extended | E2E |
| TC-04.14 | Sample data | Type "kap" in search | Only Neha Kapoor's row | Unit |
| TC-04.15 | Sample data | Type "zzz" | Row "No interviewers match "zzz"" | Unit |
| TC-04.16 | Sample data | Search "sofia" (candidate) | Marcus Daniel's row | Unit |
| TC-04.17 | 375 px wide | Open the page | Table scrolls sideways; buttons wrap; no overflow on the page | E2E |
| TC-04.18 | Keyboard only | Tab to Check In, press Enter | Check-in happens; focus stays on the row | E2E (a11y) |
