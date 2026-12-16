# Plan: Module 01, Setup codebase

Status: Draft
Inputs: [spec.md](spec.md), [test-cases.md](test-cases.md), [design.html](design.html), [design system](../../design-system/design-system.md)
Phase: P1 (see the [overall plan](../../plan.md))

## Goal

An empty app that builds, lints, tests and runs in CI, with the design tokens and shared components ready for every other module.

## Build order

1. **Scaffold.** `npm create vite@latest` with the React + TS template. Turn on `strict` in `tsconfig`. Add ESLint and Prettier. Create the folder layout from the spec, with empty `index.ts` files.
2. **Test tooling.** Vitest + React Testing Library + jsdom. Playwright with a `webServer` pointing at `npm run dev`. One smoke test in each.
3. **CI.** `.github/workflows/ci.yml`: install → lint → typecheck → unit → build → e2e. Cache `node_modules` and the Playwright browsers.
4. **Tokens and shared components.** Copy `design-system/tokens.css` to `src/styles/tokens.css` and import it once in `main.tsx`. Build `Badge`, `Button`, `Modal`, `Toast`, `StatCard` and `PersonCell` to match `layout.html`.

## Files

| File | Change |
|---|---|
| `package.json`, `vite.config.ts`, `tsconfig.json`, `.eslintrc.cjs`, `.prettierrc` | New |
| `playwright.config.ts`, `vitest.setup.ts` | New |
| `.github/workflows/ci.yml` | New |
| `src/main.tsx`, `src/App.tsx`, `src/styles/tokens.css` | New |
| `src/components/{Badge,Button,Modal,Toast,StatCard,PersonCell}.tsx` (+ `.module.css`, + `.test.tsx`) | New |

## Decisions

- Keep `tokens.css` as one plain global file, not a CSS-in-JS theme, so the design HTML and the app share the exact same file.
- `Modal` handles focus trapping, Esc and overlay click once. Modules 03, 04, 05 and 07 all reuse it.
- `PersonCell` builds initials from the first letter of the first and last word of the name.

## Risks

| Risk | What we do about it |
|---|---|
| Playwright browsers make CI slow | Cache them; install only Chromium |
| `tokens.css` copy drifts from `design-system/` | A CI step diffs the two files and fails if they differ |

## Done when

- Every task in [tasks.md](tasks.md) is Done
- TC-01.1 to TC-01.10 pass
- CI is green on the PR
