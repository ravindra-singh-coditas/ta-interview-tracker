# Plan: Module 03, App shell

Status: Draft
Inputs: [spec.md](spec.md), [test-cases.md](test-cases.md), [design.html](design.html)
Phase: P2 (see the [overall plan](../../plan.md))

## Goal

The frame both dashboards sit in: routes, sidebar, top bar, clock, toasts, and Reset demo data.

## Build order

1. **Routes.** `HashRouter` with `/security` and `/ta`, and `*` redirecting to `/security`. A `usePageTitle(title)` hook sets `document.title`.
2. **Layout.** `Shell` = `Sidebar` + `Topbar` + `<Outlet />`, using the classes from `tokens.css` (`.app`, `.sidebar`, `.main`, `.topbar`, `.content`).
3. **Clock.** A `useNow(intervalMs = 30000)` hook returning a `Date`. Both the clock and module 06's overdue hint use it.
4. **Toasts.** A `ToastProvider` with a queue (at most 3 shown, each hides after 3 s) and a `useToast()` hook. Its container has `role="status"`.
5. **Reset.** `ResetButton` opens the shared `Modal`. Confirm calls `store.reset()`, then shows a toast.
6. **Drawer.** On screens of 800 px or less, the Menu button toggles `.sidebar.open`. It closes on a link click, Esc, or a click outside.

## Files

| File | Change |
|---|---|
| `src/App.tsx` | Routes |
| `src/features/shell/{Shell,Sidebar,Topbar,Clock,ResetButton}.tsx` | New |
| `src/components/ToastProvider.tsx`, `src/lib/useNow.ts`, `src/lib/usePageTitle.ts` | New |
| `tests/e2e/shell.spec.ts` | New |

## Decisions

- Hash routes, so GitHub Pages needs no rewrite rules.
- `useNow` lives in `lib/` because both the shell and the TA dashboard need it.
- The store's `onStorageError` callback (module 02) is wired to `useToast` here.

## Risks

| Risk | What we do about it |
|---|---|
| The drawer traps focus badly on mobile | Reuse the focus handling from `Modal`; test with the keyboard |

## Done when

- Every task in [tasks.md](tasks.md) is Done
- TC-03.1 to TC-03.14 pass
