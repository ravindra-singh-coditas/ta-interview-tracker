# Module 04: Security dashboard

Status: Draft
Depends on: 02, 03 (05 adds the Photo button)
Covers: FR-3.1, FR-3.2, FR-3.4, Q1, Q4

## Purpose

The front-desk view of today's interviewers. Security uses it to check people in, attach a photo, and check them out once TA has finished with them.

## Layout

1. **Summary strip** with three small counts: Expected (Scheduled), In building (Present + InProgress + Extended + Completed), Exited.
2. **Search box**: filters by interviewer or candidate name (case-insensitive, matches part of a name).
3. **Table "Today's interviewers"**, sorted by scheduled start:

| Column | Content |
|---|---|
| Interviewer Name | Avatar (photo or initials), name, and "Department · Room" underneath |
| Candidate Name | Name, with the role underneath |
| Scheduled Time | "09:30 AM – 10:30 AM". If extended: the original end crossed out, then the revised end in orange (Q4) |
| Arrival Time | `arrivalAt` as 12-hour time, or "—". If exited, "Exit 11:02 AM" underneath |
| Interview Status | Status badge |
| Action | **Check In** · **Photo** · **Check Out** |

## Actions

| Button | Enabled when | On click |
|---|---|---|
| Check In (green) | Scheduled | `checkIn(id)`; toast "Priya Sharma checked in at 10:42 AM" |
| Photo (secondary) | Any status except Exited | Opens the photo modal (module 05). The label reads "Retake" if a photo exists |
| Check Out (primary) | Present, InProgress, Extended, Completed | See below |

### Check Out
- `canCheckOut === 'ok'` (Completed): ask for confirmation, "Check out Priya Sharma? Exit time will be recorded as 11:02 AM." Confirm calls `checkOut(id)`. Toast "Priya Sharma checked out".
- `canCheckOut === 'blocked'` (Present, InProgress, Extended): open the **Check Out guard** modal. Nothing changes.
  - Title: "Interview not completed"
  - Body: a warning alert, "{Interviewer} is currently **{status}** with {candidate} (ends {effective end}). Please contact the TA team before checking them out."
  - Shows TA contact: "TA desk · ext. 4410".
  - Buttons: **OK** (closes), and **Notify TA**, which adds an activity entry "Security asked to check out Priya Sharma (In Progress)" and shows the toast "TA notified". It does not change the status.
- Scheduled and Exited: button disabled.

## Live updates

The table reads from the store, so a TA action in another tab (start, extend, complete) shows here within 1 second, with no reload (AC-02.5).

## Empty and edge states

- Search with no matches: one row, "No interviewers match "xyz"".
- All exited: the table still lists them, with the Exited badge and rows dimmed to 60% opacity.

## Acceptance criteria

- AC-04.1 The table shows all 6 required columns for the 5 sample records.
- AC-04.2 Check In sets Present and the arrival time, and the TA dashboard updates at once.
- AC-04.3 Check Out on Completed records the exit time and sets Exited.
- AC-04.4 Check Out on Present, In Progress or Extended shows the guard and changes nothing.
- AC-04.5 Extended rows show the revised end time in orange.
- AC-04.6 Buttons are enabled or disabled exactly as in the table above.
- AC-04.7 On a 375 px screen the table scrolls sideways and the buttons wrap. Nothing is cut off.
- AC-04.8 Search filters by interviewer or candidate name; no match shows the empty-state row.
- AC-04.9 Every action works with the keyboard alone.
