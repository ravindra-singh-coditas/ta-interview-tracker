# Module 06: TA dashboard

Status: Draft
Depends on: 02, 03 (07 adds the Extend popup)
Covers: FR-4.1, FR-4.2, FR-4.3, Q3, Q5

## Purpose

Lets the TA coordinator see arrivals as they happen and move each interview through In Progress → (Extended) → Completed.

## Layout

1. **Six count cards** (from `selectCounts`, module 02), in this order:
   Total Interviews · Present Interviewers · In Progress · Extended · Completed · Exit Pending.
   Each card's left border uses its status colour. Exit Pending uses the danger colour and shows the hint "Waiting for Security check-out" when it is above 0.
2. **Filter chips** above the table: All · Waiting (Scheduled) · Present · In Progress · Extended · Completed · Exited. Each chip shows its count. Default is All.
3. **Interviews table**, sorted by scheduled start:

| Column | Content |
|---|---|
| Interviewer Name | Avatar (photo or initials), name, "Department · Room" |
| Candidate Name | Name, with the role underneath |
| Scheduled Start | 12-hour time |
| Scheduled End | 12-hour time. If extended: the original crossed out, then the revised end in orange, with the reason as a tooltip |
| Actual Arrival | `arrivalAt`, or "Not arrived" in grey |
| Interview Status | Badge |
| Actions | **Mark In Progress** · **Extend** · **Mark Completed** |

4. **Activity log** (Q5): a card under the table with the last 10 entries from `activity`, as "10:42 AM · Security · Marcus Daniel checked in". It updates live.

## Actions

| Button | Colour | Enabled when | On click |
|---|---|---|---|
| Mark In Progress | Blue | Present | `start(id)`; toast "Interview started: Priya Sharma × Arjun Mehta" |
| Extend | Orange | InProgress, Extended | Opens the Extend popup (module 07) |
| Mark Completed | Green | InProgress, Extended | `complete(id)`; toast "Interview completed. Security can now check out Priya Sharma" |

- In Scheduled status all three buttons are disabled, and the Mark In Progress tooltip says "Waiting for Security check-in" (Q3).
- In Completed and Exited status all three are disabled.

## Overdue hint

If the status is InProgress and the current time is past `effectiveEnd`, show a small orange "Overdue by 12 min" next to the badge. This nudges TA to Extend or Complete. It updates with the shell's clock tick. It is shown only; the status doesn't change.

## Live updates

A Check In or Check Out in the Security tab updates the cards, chips, table and activity log here within 1 second.

## Acceptance criteria

- AC-06.1 The six cards show correct counts for any mix of statuses.
- AC-06.2 The table shows all 7 required columns.
- AC-06.3 Buttons are enabled or disabled exactly as in the actions table.
- AC-06.4 Mark In Progress and Mark Completed change the status, and the Security dashboard updates at once.
- AC-06.5 After Mark Completed, Exit Pending goes up by 1. After Security checks the person out, it goes down by 1.
- AC-06.6 The filter chips filter the table, and their counts match.
- AC-06.7 The activity log shows actions from both dashboards, newest first.
- AC-06.8 Cards wrap 6 → 3 → 2 per row at the design-system breakpoints.
- AC-06.9 An In Progress interview past its end time shows "Overdue by N min"; an extended one within its new end doesn't.
