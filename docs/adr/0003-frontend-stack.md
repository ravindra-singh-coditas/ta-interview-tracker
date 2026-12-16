# ADR 0003: Vite + React + TypeScript + Zustand

Status: Proposed · Date: 2026-12-16 · Deciders: tech lead

## Context

The first prototype (built from the original one-shot prompt) was a single HTML file with plain JavaScript. It worked, but it was hard to test, review or extend. This version must be testable from the test cases, reviewable in small PRs, and built by AI agents one task at a time.

## Options considered

1. **A single HTML file, plain JS** (like the prototype). Zero setup; poor structure and testing.
2. **Vite + React + TypeScript + Zustand.** A common stack that AI agents know well; types protect the status rules; Zustand is a small store with `persist` built in.
3. **Next.js.** Server features we don't need (no backend, see ADR 0002), and more setup.
4. **Vue or Svelte.** Fine choices; the team and the agents are more used to React.

## Decision

Option 2. Use TypeScript in strict mode, Zustand for the single store, Vitest + React Testing Library for unit tests, and Playwright for E2E. See spec 01.

## Consequences

+ Status rules are typed (union types) and live in pure functions that are easy to test.
+ Small components map to small tasks and small PRs.
- A build step and dependencies to keep up to date (Dependabot, T-01.5).
- More setup than a single file: about half a day (T-01.1 to T-01.4).

## Revisit when

The app gains a backend: then consider a full-stack framework in a new ADR.
