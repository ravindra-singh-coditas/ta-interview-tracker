# Module 02: Shared state

Status: Draft
Depends on: 01
Covers: FR-1.1–FR-1.4, FR-2.1–FR-2.2, the status table in requirement §5, Q1–Q3, Q5

## Purpose

One store that holds every interview record and is the **only** place where a status can change. Both dashboards read from it. It saves itself to `localStorage` and keeps other open tabs in sync.

## Data model

```ts
type Status = 'Scheduled' | 'Present' | 'InProgress' | 'Extended' | 'Completed' | 'Exited';

interface Interview {
  id: string;                 // "int-1" … "int-5"
  interviewer: { name: string; department: string; room: string };
  candidate:   { name: string; role: string };
  scheduledStart: string;     // ISO date-time, today
  scheduledEnd: string;       // ISO, the original end; never changed
  revisedEnd: string | null;  // ISO, set by Extend
  extensionReason: string | null;
  arrivalAt: string | null;   // set by checkIn
  startedAt: string | null;   // set by start
  completedAt: string | null; // set by complete
  exitAt: string | null;      // set by checkOut
  photo: string | null;       // JPEG data URL, already compressed (module 05)
  status: Status;
}

interface ActivityEntry {
  id: string;
  at: string;                 // ISO
  actor: 'Security' | 'TA' | 'System';
  interviewId: string | null;
  message: string;            // "Priya Sharma checked in"
}

interface AppState {
  version: 1;
  interviews: Interview[];
  activity: ActivityEntry[];  // newest first, at most 50 entries
}
```

## Status rules (state machine)

```
Scheduled ──checkIn──▶ Present ──start──▶ InProgress ──complete──▶ Completed ──checkOut──▶ Exited
                                              │                       ▲
                                              └──extend──▶ Extended ──┘ (complete)
                                                             │  ▲
                                                             └──┘ extend again (Q2)
```

| Action | Allowed from | Result | Sets | Actor |
|---|---|---|---|---|
| `checkIn(id)` | Scheduled | Present | `arrivalAt = now` | Security |
| `start(id)` | Present | InProgress | `startedAt = now` | TA |
| `extend(id, newEnd, reason?)` | InProgress, Extended | Extended | `revisedEnd = newEnd`, `extensionReason` | TA |
| `complete(id)` | InProgress, Extended | Completed | `completedAt = now` | TA |
| `checkOut(id)` | Completed | Exited | `exitAt = now` | Security |
| `setPhoto(id, dataUrl \| null)` | any status except Exited | status unchanged | `photo` | Security |
| `reset()` | any | sample data again | everything | System |

- An action called from a status not in its "Allowed from" list does nothing and returns `{ ok: false, reason }`. The UI uses this result to show the Check Out guard (module 04).
- `extend` rejects a `newEnd` that isn't later than the current end (`revisedEnd ?? scheduledEnd`), with reason `END_NOT_LATER`.
- Every successful action except `setPhoto` adds an `ActivityEntry`.
- `canCheckOut(i)` is a pure helper. It returns `'ok'` for Completed, `'blocked'` for Present, InProgress and Extended (Q1), and `'na'` for Scheduled and Exited.

## Selectors

| Selector | Returns |
|---|---|
| `selectInterviews` | All interviews, sorted by `scheduledStart` |
| `selectCounts` | `{ total, present, inProgress, extended, completed, exitPending }` |
| `effectiveEnd(i)` | `i.revisedEnd ?? i.scheduledEnd` |

How the counts are worked out (matches the TA cards in FR-4.1):
- `total`: every interview
- `present`: interviewers in the building now, meaning status is Present, InProgress, Extended or Completed
- `inProgress`: InProgress only
- `extended`: Extended only
- `completed`: Completed + Exited (interviews that are finished)
- `exitPending`: Completed only (finished, not yet checked out)

## Persistence and sync

- Key: `ta-tracker:v1`. The whole `AppState` is saved after every action.
- On load: if the key is missing, can't be parsed, or has a different `version`, use the sample data instead.
- On load: if the saved data is from a **different calendar day**, use the sample data, so the demo always shows today.
- Sync between tabs: listen for the `storage` event on `ta-tracker:v1` and replace the in-memory state with the new value. The other tab updates in under 1 second without a reload.
- If saving fails because storage is full (`QuotaExceededError`), keep the in-memory state, show a toast ("Storage full: photo not saved"), and log the error. Never crash.

## Sample data (FR-2)

Times are built from **today's date** at load time.

| id | Interviewer | Dept · Room | Candidate (role) | Start–End | Starting status |
|---|---|---|---|---|---|
| int-1 | Priya Sharma | Engineering · Room 4B | Arjun Mehta (Senior Backend Engineer) | 09:30–10:30 | Present (arrived 09:18) |
| int-2 | Marcus Daniel | Product · Room 2A | Sofia Alvarez (Product Manager) | 10:30–11:30 | Scheduled |
| int-3 | Neha Kapoor | Finance · Room 3C | Daniel Okafor (Financial Analyst) | 11:30–12:30 | Scheduled |
| int-4 | James Whitfield | Design · Studio 1 | Aisha Rahman (UX Designer) | 14:00–15:00 | Scheduled |
| int-5 | Ananya Iyer | People · Room 1A | Rohan Verma (HR Business Partner) | 15:30–16:30 | Scheduled |

The activity log starts with one entry: "Priya Sharma checked in" at 09:18, by Security.

## Acceptance criteria

- AC-02.1 Every allowed transition in the table works and sets the right timestamp.
- AC-02.2 Every transition that isn't allowed leaves the state unchanged and returns `ok: false`.
- AC-02.3 The counts match the rules above for any mix of statuses.
- AC-02.4 State survives a reload.
- AC-02.5 A change in tab A appears in tab B within 1 second, with no reload.
- AC-02.6 `reset()` restores the 5 sample records with today's times and clears photos.
- AC-02.7 Corrupt, missing, old-version, or yesterday's data falls back to the sample data without an error.
- AC-02.8 If storage is full, the state in memory still updates, a toast explains it, and the app doesn't crash.
- AC-02.9 The activity log keeps the newest 50 entries, newest first.
