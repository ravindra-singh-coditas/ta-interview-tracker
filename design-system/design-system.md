# Design system

Status: Draft
Files: [tokens.css](tokens.css) (all values and base components), [layout.html](layout.html) (the page frame plus a gallery of every component)

## Principles

1. **Status first.** The status badge is the most important thing in each row. Its colour alone should tell you where the interviewer is.
2. **Only the next valid step.** Buttons that aren't allowed in the current status are disabled, not hidden, so the layout doesn't jump around.
3. **Calm corporate look.** Navy and white, one accent per status, no gradients.

## Colour

| Token | Value | Used for |
|---|---|---|
| `--navy-900` | #0b1f3a | Sidebar, toasts |
| `--navy-700` | #1b3a66 | Primary button, active nav item |
| `--navy-500` | #2f5ea8 | Brand mark, default stat accent |
| `--gray-50` | #f5f7fa | App background, table header |
| `--white` | #ffffff | Cards, top bar, modals |

### Status colours (from the requirements)

| Status | Class | Text | Background |
|---|---|---|---|
| Scheduled | `.badge.scheduled` | Grey #4b5563 | #eceff3 |
| Present | `.badge.present` | Green #157347 | #e3f4ea |
| In Progress | `.badge.inprogress` | Blue #1d4ed8 | #e3ecfd |
| Extended | `.badge.extended` | Orange #b45309 | #fdf0e1 |
| Completed | `.badge.completed` | Green #157347 | #e3f4ea |
| Exited | `.badge.exited` | Muted grey #6b7280 | #f3f4f6 |

Every text and background pair has a contrast ratio of at least 4.5:1 (WCAG AA).

## Type

Inter, falling back to the system font. Sizes: 12 / 13 / 14 (body) / 16 / 20 / 28 px. Weights: 400, 500, 600, 700.

## Space and shape

A 4 px spacing scale (`--sp-1` to `--sp-8`). Corner radius: 6 px for buttons and inputs, 10 px for alerts, 14 px for cards and modals, fully round for badges.

## Components

| Component | Class | Notes |
|---|---|---|
| Sidebar | `.sidebar`, `.nav a.active` | Fixed on desktop. Slides in from the left on screens of 800 px or less |
| Top bar | `.topbar` | Page title, subtitle with today's date, and the menu button on mobile |
| Stat card | `.card.stat.<status>` | Label plus a large number. The left border uses the status colour |
| Data table | `.card > .table-wrap > table` | Scrolls sideways on small screens |
| Person cell | `.person > .avatar + div` | Shows the photo, or the person's initials if there is no photo |
| Status badge | `.badge.<status>` | A dot plus the label |
| Buttons | `.btn-primary`, `-secondary`, `-success`, `-info`, `-warning` | Green = Check In / Complete, Blue = In Progress, Orange = Extend |
| Modal | `.overlay > .modal` | Head, body, foot. Closes with Esc or a click on the overlay |
| Warning alert | `.alert-warning` | Used inside the Check Out guard modal |
| Toast | `.toast` | Bottom right, disappears after 3 seconds |

## Breakpoints

| Width | Layout |
|---|---|
| > 1100 px | 6 stat cards in one row |
| 801–1100 px | Stat cards 3 per row |
| ≤ 800 px | Sidebar becomes a slide-in drawer; stat cards 2 per row; table scrolls sideways |

## Time format

12-hour time with AM or PM (for example `10:30 AM`). The top bar shows the full date (for example `Tuesday, 15 December 2026`). An empty time shows as `—`.
