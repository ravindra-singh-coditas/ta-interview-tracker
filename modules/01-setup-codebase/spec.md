# Module 01: Setup codebase

Status: Draft
Depends on: none
Covers: groundwork for every requirement

## Purpose

Create an empty, working project skeleton so every later task starts from the same base: tooling, folder layout, design tokens wired in, and tests running in CI.

## Stack decision

| Concern | Choice | Why |
|---|---|---|
| Build | Vite | Fast to start, no configuration needed |
| UI | React 18 + TypeScript (strict) | Components fit the two dashboards; types protect the status rules |
| State | Zustand + `persist` middleware | One small store shared by both dashboards, with `localStorage` built in |
| Routing | React Router (hash routes) | `#/security` and `#/ta`. Works on any static host without server rewrites |
| Styles | `design-system/tokens.css` imported once, plus CSS Modules per component | Keeps one source for tokens |
| Unit tests | Vitest + React Testing Library | Same config as Vite |
| E2E tests | Playwright | Can open two tabs to test sync between them |
| Lint / format | ESLint + Prettier | Standard |
| CI | GitHub Actions: lint → unit → build → e2e | Runs on every PR |
| Deploy | GitHub Pages (static build) | Free; no backend needed |

## Folder layout

```
src/
  main.tsx                 app entry
  App.tsx                  router + shell
  styles/tokens.css        copied from design-system/ (single source)
  store/                   module 02
  components/              shared UI: Badge, Button, Modal, Toast, StatCard, PersonCell
  features/
    shell/                 module 03
    security/              module 04
    photo/                 module 05
    ta/                    module 06
    extend/                module 07
  lib/time.ts              time formatting helpers
tests/e2e/                 Playwright specs
```

## Acceptance criteria

- AC-01.1 `npm install && npm run dev` starts the app, which shows an empty shell page.
- AC-01.2 `npm test` runs Vitest and passes (at least one smoke test).
- AC-01.3 `npm run e2e` runs Playwright against the dev server and passes (at least one smoke test).
- AC-01.4 `npm run lint` and `npm run build` pass without warnings.
- AC-01.5 The CI workflow runs all of the above on every pull request.
- AC-01.6 `tokens.css` is loaded globally. A test page shows a `.badge.present` with the correct green.
- AC-01.7 The shared components (`Badge`, `Button`, `Modal`, `Toast`, `StatCard`, `PersonCell`) exist and match `design-system/layout.html`.
- AC-01.8 CI rejects commit messages that don't follow Conventional Commits, and fails on a committed secret or a high-severity dependency issue.

## Out of scope

Any business logic. That belongs to modules 02–07.
