# Tasks: Module 01, Setup codebase

Status: Draft
Plan: [plan.md](plan.md) · Status values: `Todo` · `In Progress` · `In Review` · `Done` · `Blocked`

| ID | Task | Depends on | Check (test cases) | Status |
|---|---|---|---|---|
| T-01.1 | Set up Vite + React + TS (strict), ESLint, Prettier, folder layout | T-00.5 | TC-01.1, TC-01.4 | Todo |
| T-01.2 | Add Vitest + RTL + Playwright with smoke tests | T-01.1 | TC-01.2, TC-01.3 | Todo |
| T-01.3 | GitHub Actions CI: lint → typecheck → unit → build → e2e, plus the tokens diff check | T-01.2 | TC-01.5 | Todo |
| T-01.4 | Import tokens.css; build Badge, Button, Modal, Toast, StatCard, PersonCell | T-01.1 | TC-01.6 to TC-01.10 | Todo |
| T-01.5 | Repo hygiene: `.nvmrc`, `.gitignore`, commitlint, release-please, Dependabot, `npm audit` + gitleaks in CI | T-01.3 | Bad commit message fails CI; release PR appears after a `feat` merge | Todo |

## Task details

**T-01.1**: Done when `npm run dev` shows a blank page titled "TA Interview Tracker", and `npm run lint && npm run build` pass.

**T-01.2**: One Vitest test that renders `<App />`. One Playwright test that checks the page title.

**T-01.3**: The workflow runs on `pull_request` and on `push` to `main`.

**T-01.4**: Each component has its own test file. Compare them by eye against `design-system/layout.html` before review.

**T-01.5**: Follow [git-workflow](../../best-practices/git-workflow.md), [versioning](../../best-practices/versioning-and-releases.md) and [security](../../best-practices/security.md). Configure release-please with `bump-minor-pre-major: true`, so we stay on 0.x until 1.0.0.
