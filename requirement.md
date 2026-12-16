# Requirements: TA Interview Tracker

Status: Draft
Owner: BA
Last updated: 2026-12-15

## 1. Background

On an interview day, external or visiting interviewers arrive at the office, wait for their slot, run the interview, and leave. Right now, Security and the Talent Acquisition (TA) team don't share one view of where each interviewer is. Security doesn't know whether an interview has finished before letting someone leave, and TA doesn't know when an interviewer has arrived.

## 2. Goal

Build a working prototype that shows an interviewer's whole journey, **arrival → check-in → interview → (extension) → completion → exit**, with two dashboards that share the same live state.

This is a **demo prototype**. Speed matters more than enterprise features.

## 3. Users

| Role | What they need |
|---|---|
| **Security** (front desk) | See who is expected today, check them in, take a photo, and check them out only when TA says the interview is over |
| **TA coordinator** | See arrivals as they happen, track each interview's progress, extend interviews that run over, and mark them done |

## 4. Functional requirements

### FR-1 Shared state
- FR-1.1 Both dashboards read and write one shared state.
- FR-1.2 A change made on one dashboard appears on the other at once, without a page reload. This includes two browser tabs open side by side.
- FR-1.3 The state is saved in local storage and survives a page refresh.
- FR-1.4 A **Reset demo data** button puts the sample data back.

### FR-2 Sample data
- FR-2.1 Five sample interview records, each with a realistic interviewer name, candidate name, department, room, and a schedule for today.
- FR-2.2 Times are built from today's date, so the demo always looks current.

### FR-3 Security dashboard
- FR-3.1 A table of today's interviews with these columns: Interviewer Name, Candidate Name, Scheduled Time, Arrival Time, Interview Status, Action.
- FR-3.2 **Check In**: records the current date and time as the arrival time, sets the status to **Present**, and shows the change on the TA dashboard at once.
- FR-3.3 **Capture Photo**: take a photo with the device camera, or upload an image file. The photo is attached to the interviewer.
- FR-3.4 **Check Out**:
  - If the status is **Completed**: record the exit time and set the status to **Exited**.
  - If the status is **In Progress** or **Extended**: show a warning telling Security to contact TA before going on. The status does not change.

### FR-4 TA dashboard
- FR-4.1 Six count cards: Total Interviews, Present Interviewers, In Progress, Extended, Completed, Exit Pending.
- FR-4.2 A table with these columns: Interviewer Name, Candidate Name, Scheduled Start, Scheduled End, Actual Arrival, Interview Status, Actions.
- FR-4.3 Actions: **Mark In Progress**, **Extend Interview**, **Mark Completed**.
- FR-4.4 **Extend Interview** opens a popup where TA enters a new end time. Saving it stores the new time, sets the status to **Extended**, and shows the change on the Security dashboard at once.

### FR-5 Navigation and layout
- FR-5.1 A sidebar with two links: Security Dashboard and TA Dashboard.
- FR-5.2 The layout works on desktop, tablet, and phone.

## 5. Statuses

| Status | Meaning | Colour |
|---|---|---|
| Scheduled | Expected today, not yet arrived | Grey |
| Present | Checked in by Security | Green |
| In Progress | Interview has started | Blue |
| Extended | Interview running past its planned end | Orange |
| Completed | Interview over; interviewer still in the building | Green |
| Exited | Checked out by Security | Grey (muted) |

"Exit Pending" is not a status of its own. It is the number of interviews that are **Completed** but not yet **Exited**.

## 6. Non-functional requirements

- NFR-1 Look: modern corporate dashboard, navy blue and white theme, using the status colours above.
- NFR-2 Responsive from 360 px wide up to 1440 px and wider.
- NFR-3 Times are realistic: today's date, shown in 12-hour format (for example 10:30 AM).
- NFR-4 Photos are shrunk before saving, so local storage doesn't run out of space (it holds about 5 MB).
- NFR-5 Every button works in the demo. There are no placeholder actions.

## 7. Out of scope

- Login or any kind of authentication
- Face recognition
- External APIs, a backend, or a database
- Calendar, HR system, or other enterprise integrations
- History of past days

## 8. Success criterion

A presenter can show the full journey for one interviewer in under 3 minutes, with Security and TA open side by side:

1. Security checks the interviewer in and takes a photo.
2. TA sees them as Present and marks the interview In Progress.
3. Security tries to check them out and gets the warning.
4. TA extends the interview, and Security sees Extended with the new end time.
5. TA marks it Completed, and the Exit Pending count goes up.
6. Security checks them out. The status is Exited and the exit time is recorded.

## 9. Open questions (answer before specs are approved)

How to answer: the product owner writes the decision after `[Answer]:`, with their name and the date. Leave the proposed answer as it is, so the history stays visible. If an answer differs from the proposal, update the specs listed under "Affects" in the same PR, and update [traceability.md](traceability.md).

### Q1. Should Check Out also be blocked, with the same warning, when the status is **Present** (arrived, interview not started)?
- Proposed: Yes. Show the same "contact TA" warning.
- Affects: spec 02 (`canCheckOut`), spec 04
- [Answer]:

### Q2. Can an interview be extended more than once?
- Proposed: Yes. Each extension must end later than the current end time.
- Affects: spec 02 (`extend`), spec 07
- [Answer]:

### Q3. Can TA mark an interview In Progress before Security checks the interviewer in?
- Proposed: No. The interviewer must be Present first.
- Affects: spec 02 (`start`), spec 06
- [Answer]:

### Q4. Does Security need to see the new end time after an extension?
- Proposed: Yes. Show it next to the scheduled time.
- Affects: spec 04
- [Answer]:

### Q5. Should we keep an activity log of who did what?
- Proposed: Yes, a simple log on the TA dashboard. It is nice to have, not required.
- Affects: spec 02 (activity), spec 06
- [Answer]:

### Q6. Is a photo required before check-in?
- Proposed: No. It is optional and can be added at any time.
- Affects: spec 05
- [Answer]:
