# Test cases: Module 03, App shell

Status: Draft

| ID | Scenario | Steps | Expected | Type |
|---|---|---|---|---|
| TC-03.1 | Default route | Open `/` | Redirected to `#/security`; "Security Dashboard" link is active | E2E |
| TC-03.2 | Navigate | Click "TA Dashboard" | URL is `#/ta`; heading "TA Dashboard"; the link has `aria-current="page"` | E2E |
| TC-03.3 | Unknown route | Open `#/foo` | Redirected to `#/security` | Unit |
| TC-03.4 | Tab title | Go to TA | `document.title` = "TA Dashboard · TA Interview Tracker" | Unit |
| TC-03.5 | Date in top bar | Fake clock 2026-12-15 | Shows "Tuesday, 15 December 2026" | Unit |
| TC-03.6 | Clock ticks | Fake clock 10:00, advance 60 s | Clock reads 10:01 AM | Unit |
| TC-03.7 | Reset: cancel | Check in int-2, click Reset, then Cancel | Modal closes; int-2 still Present | E2E |
| TC-03.8 | Reset: confirm | Check in int-2, click Reset, then Reset | int-2 is Scheduled; toast "Demo data reset" | E2E |
| TC-03.9 | Reset reaches other tabs | Two tabs; reset in tab A | Tab B shows the sample data | E2E |
| TC-03.10 | Mobile drawer | 375 px wide | Sidebar hidden; Menu opens it; a nav link click closes it | E2E |
| TC-03.11 | Drawer Esc | Drawer open, press Esc | Drawer closes | Unit |
| TC-03.12 | Toast auto-hide | `show('x')`, advance 3 s | Toast gone | Unit |
| TC-03.13 | Toast limit | `show` 5 times | At most 3 shown | Unit |
| TC-03.14 | Visual check | Screenshot at 1440 / 1024 / 768 / 375 | Matches the design within the snapshot threshold | E2E (visual) |
