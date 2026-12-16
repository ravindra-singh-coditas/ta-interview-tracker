# Module 03: App shell

Status: Draft
Depends on: 01, 02
Covers: FR-1.4, FR-5.1, FR-5.2, NFR-1–NFR-3

## Purpose

The frame around both dashboards: sidebar navigation, top bar, live clock, the Reset demo data button, and toasts.

## Behaviour

### Routing
- `#/security` shows the Security dashboard. `#/ta` shows the TA dashboard.
- `#/` and any unknown route redirect to `#/security`.
- The active sidebar link is highlighted (`.nav a.active`) and has `aria-current="page"`.
- The browser tab title changes to "Security Dashboard · TA Interview Tracker" or "TA Dashboard · TA Interview Tracker".

### Top bar
- Shows the page title, and below it today's full date (for example "Tuesday, 15 December 2026").
- On screens of 800 px or less, shows a **Menu** button that opens the sidebar as a drawer.

### Sidebar
- Brand: "TA" mark + "Interview Tracker".
- Nav links: Security Dashboard, TA Dashboard.
- Footer: a live clock (12-hour, updates every 30 s), and the **Reset demo data** button.
- In drawer mode (≤ 800 px): it closes when you click a nav link, press Esc, or click outside it.

### Reset demo data
- Clicking it opens a confirm modal: "Reset demo data? All check-ins, photos and changes made today will be lost." Buttons: **Cancel** and **Reset**.
- **Reset** calls `store.reset()`, closes the modal, and shows the toast "Demo data reset".
- The reset reaches every open tab (through module 02's sync).

### Toasts
- A small global toast queue. Bottom right, auto-hides after 3 s, at most 3 shown at once.
- Uses `role="status"` so screen readers announce it.
- Other modules show toasts through `useToast().show(message)`.

## Acceptance criteria

- AC-03.1 Both routes render inside the same shell; the active link is highlighted.
- AC-03.2 Unknown routes redirect to `#/security`.
- AC-03.3 The clock shows the current time and updates on its own.
- AC-03.4 Reset asks for confirmation, then restores the sample data in every open tab.
- AC-03.5 At ≤ 800 px the sidebar is hidden and opens from the Menu button.
- AC-03.6 The layout matches `design-system/layout.html` at 1440, 1024, 768 and 375 px.
- AC-03.7 Toasts hide after 3 s, and at most 3 are shown at once.
