# Plan: Module 02, Shared state

Status: Draft
Inputs: [spec.md](spec.md), [test-cases.md](test-cases.md), [design.html](design.html)
Phase: P1 (see the [overall plan](../../plan.md))

## Goal

One tested store that holds every status rule, saves itself, and keeps open tabs in sync. Every screen depends on it, so it's built first and tested the most.

## Build order

1. **Types and time helpers.** `Status`, `Interview`, `ActivityEntry` and `AppState` in `store/types.ts`. `lib/time.ts` with `todayAt('09:30')`, `formatTime(iso)` (12-hour) and `formatDate(iso)`.
2. **Sample data.** `store/seed.ts` exports `buildSeed(now: Date): AppState`. It's a pure function, so tests can pass in a fixed date.
3. **Transitions.** `store/transitions.ts` has pure functions `(interview, now, ...args) → { ok, next | reason }`, plus `canCheckOut`. There's no Zustand here yet. This is where the status rules live.
4. **Store.** `store/interviews.ts` is a Zustand store whose actions call the transitions, add activity entries (capped at 50), and return the result. `store/selectors.ts` holds `selectInterviews`, `selectCounts` and `effectiveEnd`.
5. **Persistence.** The `persist` middleware, using a custom `storage` that:
   - checks `version` and the saved day, and falls back to `buildSeed` otherwise
   - catches `QuotaExceededError` and shows a toast through an injected callback
6. **Sync between tabs.** A `window.addEventListener('storage', …)` that calls `useStore.persist.rehydrate()` when the key `ta-tracker:v1` changes.

## Files

| File | Change |
|---|---|
| `src/store/types.ts`, `seed.ts`, `transitions.ts`, `interviews.ts`, `selectors.ts`, `persist.ts`, `sync.ts` | New |
| `src/lib/time.ts` | New |
| `src/store/*.test.ts`, `tests/e2e/sync.spec.ts` | New |

## Decisions

- **Rules in pure functions, not inside the store.** That makes them easy to unit test (TC-02.1 to TC-02.15) without rendering anything.
- **Actions return `{ ok, reason }`** instead of throwing, so the UI can show the Check Out guard without a try/catch.
- **Store everything as ISO strings.** Format only when showing it on screen.
- **Toast is injected.** The store takes an `onStorageError` callback, so it doesn't import UI code.

## Risks

| Risk | What we do about it |
|---|---|
| Rehydrating in the middle of an action causes a flicker | Rehydrate only on `storage` events from other tabs, never in the same tab |
| Tests depend on the real clock | `vi.setSystemTime` in every test; `buildSeed(now)` takes the date as an argument |

## Done when

- Every task in [tasks.md](tasks.md) is Done
- TC-02.1 to TC-02.27 pass
- 100% branch coverage on `transitions.ts`
