# Unit and component testing (Vitest + React Testing Library)

Status: Draft

## The test pyramid for this project

```
        ▲  E2E (Playwright)       ~15 tests: journeys, two-tab sync, camera, visual
       ▲▲▲ Component (RTL)        ~60 tests: each screen and modal, buttons enabled/disabled
     ▲▲▲▲▲ Unit (Vitest)          ~80 tests: transitions, selectors, time maths, compression
```

Put each test at the **lowest level that can prove it**. Status rules are tested as pure functions, not by clicking through the UI.

## Rules

1. **Every TC ID gets a test, named after it.**
   ```ts
   it('TC-02.5: rejects extend when new end equals current end', () => { … })
   ```
   Then `grep TC-02.5` finds the test, and a reviewer can check coverage against `test-cases.md`.
2. **Arrange, Act, Assert**, with one behaviour per test.
3. **Fix the clock.** `vi.useFakeTimers(); vi.setSystemTime(new Date('2026-12-15T10:42:00'))`. Never depend on the real time.
4. **Build test data with factories**, not copy-pasted objects:
   ```ts
   const interview = makeInterview({ status: 'InProgress', scheduledEnd: at('10:30') });
   ```
5. **Reset state between tests.** Clear `localStorage` and reset the store in `beforeEach`.
6. **Table-driven tests** for rules with many cases (`it.each`): every status × every button.

## React Testing Library

- Query like a user does, in this order: `getByRole` → `getByLabelText` → `getByText`. Use `getByTestId` only as a last resort.
  ```ts
  await user.click(screen.getByRole('button', { name: 'Check In' }));
  expect(screen.getByText('Present')).toBeInTheDocument();
  ```
- Use `userEvent`, not `fireEvent`. It behaves like a real user (focus, keyboard).
- Test **what the user sees**, not internal state. Don't assert on store internals from a component test.
- Use `findBy…` for anything that appears after an `await`.
- Don't use snapshot tests for components. They break on every change and nobody reads the diff. Use Playwright visual tests instead.

## Mocks

- Mock **only the edges**: `navigator.mediaDevices`, `localStorage` errors, canvas. Never mock the store to test a component. Use the real store with test data.
- Restore mocks in `afterEach` (`vi.restoreAllMocks()`).

## Coverage

| Area | Target |
|---|---|
| `store/transitions.ts` | 100% branches |
| `store/`, `lib/`, `features/*/…Math.ts` | ≥ 90% lines |
| Components | ≥ 80% lines |
| Overall | ≥ 85% lines; CI fails below this |

Coverage is a smoke alarm, not a goal. Missing TC IDs matter more than a percentage.

## Speed

- The whole unit suite should run in under 20 seconds. If a test is slow, it is probably doing E2E work at the wrong level.
- Run `vitest --watch` while coding; CI runs `vitest run --coverage`.
