# Plan: Module 06, TA dashboard

Status: Draft
Inputs: [spec.md](spec.md), [test-cases.md](test-cases.md), [design.html](design.html)
Phase: P3 (see the [overall plan](../../plan.md)). Can be built at the same time as module 04.

## Goal

The TA view: six live counts, the interviews table with Mark In Progress and Mark Completed, filters, an overdue hint, and the activity log.

## Build order

1. **Count cards.** `StatsRow` reads `selectCounts` and renders six `StatCard`s. Exit Pending shows its hint when it is above 0.
2. **Table.** `TaRow` renders the 7 columns, reusing `ScheduledTime` (from module 04) for the end column, and `PersonCell`.
3. **Actions.** Mark In Progress → `start(id)`. Mark Completed → `complete(id)`. Each shows a toast. Extend is only a placeholder button here; module 07 wires it up.
4. **Overdue hint.** `useNow()` from module 03. Show "Overdue by N min" when the status is InProgress and `now > effectiveEnd`.
5. **Filter chips.** Local state for the selected filter. Each chip's count comes from the same list.
6. **Activity log.** Reads `activity.slice(0, 10)`.

## Files

| File | Change |
|---|---|
| `src/features/ta/{TaDashboard,StatsRow,TaRow,FilterChips,ActivityLog,OverdueHint}.tsx` | New |
| `tests/e2e/ta.spec.ts` | New |

## Decisions

- Counts come **only** from `selectCounts` (module 02). The TA page never counts statuses itself, so the numbers can't disagree.
- The overdue hint is display only. It never changes the status.
- If 04 and 06 are built in parallel and both need `ScheduledTime`, whichever merges first owns it; the other rebases onto it.

## Risks

| Risk | What we do about it |
|---|---|
| Overdue minutes are wrong around midnight | Work it out from ISO timestamps, not wall-clock strings |
| Re-rendering every 30 s from `useNow` | Only `OverdueHint` subscribes to `useNow`, not the whole table |

## Done when

- Every task in [tasks.md](tasks.md) is Done
- TC-06.1 to TC-06.16 pass (TC-06.17 is the full journey, in T-08.1)
