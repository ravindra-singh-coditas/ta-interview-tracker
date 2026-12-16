# Plan: Module 04, Security dashboard

Status: Draft
Inputs: [spec.md](spec.md), [test-cases.md](test-cases.md), [design.html](design.html)
Phase: P3 (see the [overall plan](../../plan.md)). Can be built at the same time as module 06.

## Goal

The front-desk table with Check In, Check Out, and the "contact TA" guard. It reads everything from the store and contains no status rules of its own.

## Build order

1. **Table.** `SecurityDashboard` reads `selectInterviews`. A `SecurityRow` renders the 6 columns. `ScheduledTime` shows the crossed-out and revised end when `revisedEnd` is set.
2. **Summary strip.** Three small counts worked out from the same list (Expected, In building, Exited).
3. **Check In.** Calls `checkIn(id)`; when it returns `ok`, show a toast.
4. **Check Out.** `canCheckOut(i)` decides what happens:
   - `'ok'`: a confirm modal, then `checkOut(id)`
   - `'blocked'`: `CheckOutGuardModal`, with **Notify TA**, which adds an activity entry through a new store action, `logActivity`
5. **Search and empty state.** A controlled input that filters by interviewer or candidate name.
6. **Mobile.** Check that the `.table-wrap` scrolls sideways and `.actions` wraps at 375 px.

## Files

| File | Change |
|---|---|
| `src/features/security/{SecurityDashboard,SecurityRow,SummaryStrip,CheckOutGuardModal,CheckOutConfirmModal}.tsx` | New |
| `src/components/ScheduledTime.tsx` | New, shared with module 06 |
| `src/store/interviews.ts` | Add `logActivity(actor, interviewId, message)` |
| `tests/e2e/security.spec.ts` | New |

## Decisions

- Buttons stay **disabled, not hidden**, so the row layout doesn't jump around (design-system principle 2).
- `ScheduledTime` is shared between modules 04 and 06, so extended times look the same on both dashboards.
- The Photo button is only a placeholder here. Module 05 wires it up.

## Risks

| Risk | What we do about it |
|---|---|
| The guard text gets out of step with the spec | Build the text from status + `effectiveEnd`; TC-04.6 and TC-04.7 check it |

## Done when

- Every task in [tasks.md](tasks.md) is Done
- TC-04.1 to TC-04.18 pass
