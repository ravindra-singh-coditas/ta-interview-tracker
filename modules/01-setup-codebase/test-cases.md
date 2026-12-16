# Test cases: Module 01, Setup codebase

Status: Draft

| ID | Check | Steps | Expected | Type |
|---|---|---|---|---|
| TC-01.1 | Dev server starts | `npm install`, then `npm run dev` | Served on localhost; the shell renders with no console errors | Manual / CI |
| TC-01.2 | Unit test runner | `npm test` | Exit code 0; smoke test passes | CI |
| TC-01.3 | E2E runner | `npm run e2e` | Playwright opens the app; the page title is "TA Interview Tracker" | CI |
| TC-01.4 | Lint and build | `npm run lint && npm run build` | Both exit 0; `dist/` is created | CI |
| TC-01.5 | CI on PR | Open a PR | The workflow runs lint, unit, build and e2e; all green | CI |
| TC-01.6 | Tokens loaded | Render `<Badge status="present" />` | Computed colour is `rgb(21, 115, 71)` | Unit |
| TC-01.7 | Badge variants | Render a badge for each of the 6 statuses | Each has the right class and label | Unit |
| TC-01.8 | Modal basics | Open a `Modal`; press Esc; click the overlay | Closes both times; focus goes back to the button that opened it | Unit |
| TC-01.9 | PersonCell fallback | Render with no photo, name "Priya Sharma" | Shows initials "PS" | Unit |
| TC-01.10 | PersonCell photo | Render with a photo data URL | Shows an `<img>` with alt text "Photo of Priya Sharma" | Unit |
| TC-01.11 | Commit format | Open a PR with a commit message "update stuff" | The commitlint check fails | CI |
| TC-01.12 | Secret scan | Open a PR that adds a fake AWS-style key to a file | The gitleaks check fails | CI |
