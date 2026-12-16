# Tasks: Module 05, Photo capture

Status: Draft
Plan: [plan.md](plan.md) · Status values: `Todo` · `In Progress` · `In Review` · `Done` · `Blocked`

| ID | Task | Depends on | Check (test cases) | Status |
|---|---|---|---|---|
| T-05.1 | `compressImage` (pure function) | T-01.1 | TC-05.10, TC-05.11 | Todo |
| T-05.2 | Photo modal: Upload tab + validation + preview | T-04.1, T-05.1 | TC-05.1, TC-05.7 to TC-05.9 | Todo |
| T-05.3 | Photo modal: Camera tab (`useCamera`) + fallback + always stop the stream | T-05.2 | TC-05.2 to TC-05.6 | Todo |
| T-05.4 | Save / remove photo; avatar in both tables; Exited rule | T-05.2 | TC-05.12 to TC-05.14 | Todo |
| T-05.5 | Manual camera check on real devices | T-05.3 | TC-05.15 | Todo |

## Task details

**T-05.1**: jsdom has no real canvas. Use the `canvas` npm package in Vitest, or run this test in Playwright's browser mode.

**T-05.3**: Mock `navigator.mediaDevices.getUserMedia` in unit tests. In e2e, launch Chromium with `--use-fake-ui-for-media-stream --use-fake-device-for-media-stream`.

**T-05.5**: Record the results (device, browser, pass or fail) in the PR description.
