# Module 07: Extend interview

Status: Draft
Depends on: 02, 03, 06
Covers: FR-4.4, Q2, Q4

## Purpose

Lets TA push an interview's end time later when it runs over, so Security knows the interviewer will be staying longer.

## Popup

Opened by **Extend** on a TA row (enabled only for InProgress and Extended).

| Element | Detail |
|---|---|
| Title | "Extend interview" |
| Context line | "Priya Sharma × Arjun Mehta · Room 4B" |
| Current end | "Current end: 10:30 AM". If already extended: "Current end: 11:00 AM (originally 10:30 AM)" |
| Quick picks | Chips **+15 min**, **+30 min**, **+45 min**, **+60 min**. Each sets the time field to current end + N |
| New end time | `<input type="time" step="300">`. Defaults to current end + 30 min |
| Reason (optional) | Text field, at most 120 characters, placeholder "e.g. Extra coding round" |
| Preview | "New end 11:00 AM · +30 min" (updates as you type) |
| Buttons | **Cancel** · **Save extension** (orange) |

## Validation

- The new end must be **later than the current end** (`effectiveEnd`). Otherwise show the error "New end time must be after 10:30 AM" and disable Save.
- The new end must be the **same day**, no later than 11:59 PM. Quick picks that would go past midnight are disabled.
- The store's `END_NOT_LATER` check is the final guard. The popup checks first so the user never hits it.

## On save

1. Call `extend(id, newEndISO, reason || null)`.
2. Close the popup. Show the toast "Extended to 11:00 AM: Priya Sharma".
3. The TA row shows the Extended badge and the end time crossed out then revised. The reason appears as a tooltip.
4. The Security dashboard shows the same change within 1 s, including in another tab (FR-4.4).
5. Activity: "Priya Sharma extended to 11:00 AM (+30 min)".

## Accessibility

- Focus moves to the time field when the popup opens, and goes back to the Extend button when it closes.
- Esc closes it. Enter in the form saves it if the input is valid.
- The error text is linked to the field with `aria-describedby`.

## Acceptance criteria

- AC-07.1 Extend opens the popup with the correct current end and a default of +30 min.
- AC-07.2 Quick picks set the time correctly, counting from the current (possibly already revised) end.
- AC-07.3 An earlier or equal time can't be saved.
- AC-07.4 Saving sets Extended plus the revised end, and both dashboards update at once.
- AC-07.5 An Extended interview can be extended again (Q2).
- AC-07.6 Cancel or Esc changes nothing.
- AC-07.7 Enter saves when the input is valid; errors are linked to the field for screen readers.
- AC-07.8 The reason is limited to 120 characters.
