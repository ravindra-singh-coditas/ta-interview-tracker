# Contributing

Thanks for helping. This project follows **AIDLC**: docs are reviewed and approved before code. Read [AIDLC.md](AIDLC.md) and [BEST-PRACTICES.md](BEST-PRACTICES.md) first.

## 1. Set up

> The code scaffold arrives with task T-01.1. Until then the repo has docs only.

```bash
git clone https://github.com/ravindra-singh-coditas/ta-interview-tracker.git
cd ta-interview-tracker
nvm use            # Node version from .nvmrc
npm ci
npm run dev        # http://localhost:5173
```

| Command | Does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm test` | Unit tests (Vitest) |
| `npm run e2e` | E2E tests (Playwright) |
| `npm run lint` | ESLint + Prettier check |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run build` | Production build to `dist/` |

## 2. Pick a task

1. Open [tasks.md](tasks.md) and follow the link to a module's `tasks.md`.
2. Pick a task that is `Todo` and whose dependencies are all `Done`.
3. Check that the module's docs are `Status: Approved`. If they're not, the task isn't ready.
4. Set the task to `In Progress`.

## 3. Do the work

- Branch: `feat/t-04.3-checkout-guard` (see [git workflow](best-practices/git-workflow.md)).
- Write the tests for the task's TC IDs first, then the code.
- Follow [code style](best-practices/code-style.md), [unit testing](best-practices/testing-unit.md) and [E2E testing](best-practices/testing-e2e-playwright.md).
- Commits: Conventional Commits, for example `feat(security): add check-out guard modal (T-04.3)`.
- If the spec is wrong or unclear, **stop** and open a docs PR to fix the spec first.

## 4. Open a pull request

- One task per PR. Fill in the PR template.
- CI must be green before asking for review.
- A reviewer checks it against the spec, the test cases, the design, and the unslop checklist.
- Squash merge, then set the task to `Done` with the PR link.

## Using an AI agent

Agents follow [CLAUDE.md](CLAUDE.md). The person who opens the PR owns every line, whoever or whatever wrote it.

## Code of conduct

Be respectful and constructive. Review the code, not the person.
