# Rules for AI agents in this repo

This repo follows AIDLC. Read [AIDLC.md](AIDLC.md) and [BEST-PRACTICES.md](BEST-PRACTICES.md) once. The rules below are the short version.

## Before writing code

- Work on one task from a module's `tasks.md` (indexed in [tasks.md](tasks.md)) at a time, and use its ID (for example `T-04.2`) in the branch name and commit message.
- Check that the task's module docs are `Status: Approved`. If they are not, stop and say so. Do not write code against a draft.
- Load only: this file, the task's module folder (`spec.md`, `test-cases.md`, `design.html`, `plan.md`, `tasks.md`), `design-system/design-system.md`, `design-system/tokens.css`, and the source files the task names.

## While writing code

- Do what the spec says, nothing more. If the spec is unclear or wrong, stop and propose a spec change instead of guessing.
- Use the design tokens from `design-system/tokens.css` for every colour, spacing, radius and font size. Do not hard-code values.
- Change status only through the store's actions (module 02). Components never write to local storage themselves.
- Every test case ID in the module's `test-cases.md` that the task covers must have an automated test, or a written manual check if it can't be automated (camera, for example).

## When the task is done

- Run the tests and the linter. Report failures as they are; don't hide them.
- Set the task's status in the module's `tasks.md` to `Done`, along with the PR link.
- Keep the PR small: one task, or a few closely related tasks in the same module.
- If you changed a requirement, AC, TC or task, update `traceability.md` too.
- If you made a decision that's hard to undo, propose an ADR in `docs/adr/` instead of just doing it.

## Stack (fixed in module 01)

Vite + React + TypeScript, Zustand for state, Vitest + React Testing Library for unit tests, Playwright for end-to-end tests. No backend. Data is kept in `localStorage`.
