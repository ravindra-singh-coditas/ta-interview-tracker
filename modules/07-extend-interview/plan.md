# Plan: Module 07, Extend interview

Status: Draft
Inputs: [spec.md](spec.md), [test-cases.md](test-cases.md), [design.html](design.html)
Phase: P4 (see the [overall plan](../../plan.md)). Can be built at the same time as module 05.

## Goal

A popup that lets TA push the end time later, validated so a bad time can't be saved, and reflected on both dashboards.

## Build order

1. **Pure helpers.** `features/extend/extendMath.ts`: `addMinutes(iso, n)`, `isSameDay`, `minutesBetween`, `validateNewEnd(currentEnd, candidate) → error | null`. Unit tested.
2. **Popup UI.** `ExtendModal` on the shared `Modal`: context line, current end (plus the original, if already extended), quick-pick chips, time input (default +30), reason (max 120), preview.
3. **Validation.** Run `validateNewEnd` on every change. Disable Save on error. Disable quick picks that would go past midnight. Set `aria-invalid` and `aria-describedby`.
4. **Save.** Convert the `HH:mm` input to an ISO time on the same day. Call `extend(id, iso, reason)` and close. Show a toast. The store adds the activity entry.
5. **Wire up.** The Extend button on `TaRow` opens the modal with that interview. Focus goes back to it on close.

## Files

| File | Change |
|---|---|
| `src/features/extend/{ExtendModal.tsx,extendMath.ts}` | New |
| `src/features/ta/TaRow.tsx` | Wire up the Extend button |
| `tests/e2e/extend.spec.ts` | New |

## Decisions

- **The popup validates first; the store is the final guard.** Both use the same rule ("later than `effectiveEnd`"), so they can't disagree.
- **Use `<input type="time">`**, not a custom picker. It's native, accessible, and good on mobile.
- The activity message includes the added minutes ("+30 min"), worked out from the current end, not the original.

## Risks

| Risk | What we do about it |
|---|---|
| `type="time"` looks different in each browser | Accept the native look; check it in Chrome, Safari and Firefox |
| Time zone errors when converting HH:mm to ISO | Build it from the local date of `scheduledStart`; tests cover it |

## Done when

- Every task in [tasks.md](tasks.md) is Done
- TC-07.1 to TC-07.15 pass
