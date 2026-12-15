# Test cases: Module 07, Extend interview

Status: Draft
Fake clock: 2026-12-15 10:42. int-1 is InProgress, end 10:30, unless stated otherwise.

| ID | Given | When | Then | Type |
|---|---|---|---|---|
| TC-07.1 | int-1 InProgress | Click Extend | Popup; "Current end: 10:30 AM"; field = 11:00; focus on the field | Unit |
| TC-07.2 | int-1 Extended, revised 11:00 | Click Extend | "Current end: 11:00 AM (originally 10:30 AM)"; field = 11:30 | Unit |
| TC-07.3 | Popup open | Click +15 / +45 / +60 | Field 10:45 / 11:15 / 11:30 | Unit |
| TC-07.4 | Popup open | Set field to 10:30 | Error "New end time must be after 10:30 AM"; Save disabled | Unit |
| TC-07.5 | Popup open | Set field to 10:00 | Same error | Unit |
| TC-07.6 | int with end 11:30 PM | Open popup | +45 and +60 disabled (past midnight) | Unit |
| TC-07.7 | Popup open | Set 11:00, reason "Extra coding round", Save | Status Extended; revisedEnd 11:00; reason saved; toast "Extended to 11:00 AM: Priya Sharma" | Unit |
| TC-07.8 | After TC-07.7 | Look at the TA row | End cell "~~10:30 AM~~ 11:00 AM"; tooltip shows the reason | Unit |
| TC-07.9 | Two tabs; TA saves an extension | Look at the Security tab | Extended badge and new end within 1 s | E2E |
| TC-07.10 | int-1 Extended to 11:00 | Extend again to 11:30 | revisedEnd 11:30; activity "(+30 min)" | Unit |
| TC-07.11 | Popup open, field changed | Click Cancel / press Esc | Popup closes; state unchanged; focus back on Extend | Unit |
| TC-07.12 | Popup open, valid | Press Enter | Saves (same as clicking Save) | Unit |
| TC-07.13 | Reason 150 chars | Type | Input stops at 120 | Unit |
| TC-07.14 | int-1 Present or Completed | Look at the row | Extend button disabled | Unit |
| TC-07.15 | Error shown | Inspect the field | `aria-invalid="true"`; `aria-describedby` points to the error | Unit (a11y) |
