# Accessibility (a11y)

Status: Draft
Target: **WCAG 2.2 level AA**. Lighthouse accessibility score ≥ 95 (T-08.3).

## Why it matters here

Front-desk staff may use the dashboard on a tablet, with gloves, in bright light, or with the zoom turned up. Accessible UI is easier for everyone, and it's far cheaper to build in than to fix later.

## Rules

### Structure
- One `<h1>` per page (the page title in the top bar). Headings in order, without skipping levels.
- Landmarks: `<nav>` for the sidebar, `<main>` for content, `<header>` for the top bar.
- Real `<table>` with `<th scope="col">` for the dashboards. Not divs styled to look like a table.
- `<button>` for actions, `<a>` for navigation. Never a clickable `<div>`.

### Keyboard
- Everything works with the keyboard alone: Tab, Shift+Tab, Enter, Space, Esc.
- A **visible focus ring** on every interactive element. Never `outline: none` without a replacement.
- Tab order follows the visual order. No positive `tabindex`.

### Modals (guard, confirm, photo, extend, reset)
- `role="dialog"` (or `alertdialog` for the check-out guard), `aria-modal="true"`, `aria-labelledby` pointing to the title.
- When it opens, move focus inside (to the first field, or to the main button). Keep focus inside while it's open. When it closes, send focus back to the button that opened it.
- Esc closes it.

### Colour and contrast
- Text contrast ≥ 4.5:1; large text and UI parts ≥ 3:1. The design-system status colours already meet this.
- **Never use colour alone.** Status badges show a text label as well as a colour, and the extended end time has a crossed-out old value as well as the orange.

### Forms
- Every input has a `<label>`. A placeholder is not a label.
- Errors: text next to the field, `aria-invalid="true"`, and `aria-describedby` pointing to the error.
- Disabled buttons explain why with a tooltip ("Waiting for Security check-in"). Also put the reason in visible or `aria-describedby` text, because tooltips don't reach every user.

### Live updates
- Toasts go in a `role="status"` region, so screen readers announce them.
- Changes arriving from the other tab should **not** be announced one by one. That would be noise. The counts and badges update quietly.

### Media
- The photo `<img>` has `alt="Photo of {name}"`. Initials avatars are `aria-hidden`, because the name is already next to them.
- The camera preview has a label, and Capture is a real button.

### Motion and zoom
- Respect `prefers-reduced-motion` (no drawer slide or toast animation).
- The layout works at 200% zoom and 320 px wide without scrolling sideways, except inside the data table.

## Testing

| How | When |
|---|---|
| `eslint-plugin-jsx-a11y` | Every save (lint) |
| `@axe-core/playwright` scan on each page and each open modal | Every PR (E2E) |
| Keyboard-only walk through the full journey | Before each release |
| Screen reader check (VoiceOver on Mac/iOS) on the journey | Before 1.0.0 |
| Lighthouse | T-08.3 |
