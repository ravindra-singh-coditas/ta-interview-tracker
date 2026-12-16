# E2E testing with Playwright

Status: Draft
Covers: TC IDs marked **E2E** in the modules' `test-cases.md`

## What E2E is for here

- The full interviewer journey (TC-06.17)
- **Sync between two tabs** (TC-02.20, TC-02.21, TC-04.4, TC-07.9)
- Persistence across reloads (TC-02.19)
- Camera capture with a fake device (TC-05.2)
- Responsive layouts and visual snapshots (TC-03.14, TC-06.16)

Everything else belongs in [unit tests](testing-unit.md).

## Project layout

```
tests/e2e/
  fixtures.ts          custom fixtures: securityPage, taPage, fixed clock
  pages/               page objects: SecurityPage.ts, TaPage.ts, ExtendModal.ts
  journey.spec.ts
  sync.spec.ts
  photo.spec.ts
  visual.spec.ts
playwright.config.ts
```

## Config essentials

```ts
// playwright.config.ts (outline)
export default defineConfig({
  testDir: 'tests/e2e',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  reporter: process.env.CI ? [['html'], ['github']] : 'list',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  webServer: { command: 'npm run dev', url: 'http://localhost:5173', reuseExistingServer: !process.env.CI },
  projects: [
    { name: 'desktop-chrome', use: { ...devices['Desktop Chrome'] } },
    { name: 'mobile-safari', use: { ...devices['iPhone 13'] } },
  ],
});
```

## Rules

1. **Locate like a user**: `getByRole`, `getByLabel`, `getByText`. No CSS selectors or XPath. Add a `data-testid` only when nothing else is unique (a table row: `data-testid="row-int-2"`).
2. **Use web-first assertions** that wait on their own: `await expect(row.getByText('Present')).toBeVisible()`. **Never** `page.waitForTimeout()`.
3. **Each test starts clean.** Each test gets a fresh browser context, so `localStorage` is empty and the sample data loads.
4. **Fix the clock** with `page.clock`, so times on screen are predictable:
   ```ts
   await page.clock.setFixedTime(new Date('2026-12-15T10:42:00'));
   ```
5. **Use page objects** for repeated actions (`securityPage.checkIn('Marcus Daniel')`), so a UI change means one fix.
6. **Name tests after the TC ID**: `test('TC-02.20: check-in in tab A appears in tab B', …)`.
7. **Make tests independent.** Any test can run alone and in any order.

## Testing sync between two tabs

Both pages must share **one browser context**, because `localStorage` and the `storage` event are shared per context:

```ts
test('TC-02.20: check-in in Security tab appears in TA tab', async ({ context }) => {
  const security = await context.newPage();
  const ta = await context.newPage();
  await security.goto('/#/security');
  await ta.goto('/#/ta');

  await security.getByTestId('row-int-2').getByRole('button', { name: 'Check In' }).click();

  await expect(ta.getByTestId('row-int-2').getByText('Present')).toBeVisible({ timeout: 1000 });
});
```

## Testing the camera

Launch Chromium with fake media and grant the permission:

```ts
// in the photo project
use: {
  permissions: ['camera'],
  launchOptions: { args: ['--use-fake-ui-for-media-stream', '--use-fake-device-for-media-stream'] },
}
```

Test the denied path in unit tests (mock `getUserMedia`). Check real devices by hand (TC-05.15).

## Visual tests

- `await expect(page).toHaveScreenshot('security-1440.png')` at 1440, 1024, 768 and 375 px.
- Fix the clock and mask live content (the clock) so screenshots are stable: `mask: [page.getByTestId('clock')]`.
- Generate the baselines **in CI's Linux image** (or the Playwright Docker image), never on a Mac. Fonts render differently.
- Update baselines only on purpose: `npx playwright test --update-snapshots`, and review the image diff in the PR.

## Flaky tests

- A flaky test is a bug. Fix it or quarantine it (`test.fixme`) with an issue link. Never just raise the retry count.
- Look at the trace (`npx playwright show-trace`). It usually shows a missing wait or a test that depends on another.

## CI

- Install only the browsers needed: `npx playwright install --with-deps chromium webkit`.
- Upload `playwright-report/` as an artifact on failure.
- Shard if the suite grows past about 5 minutes (`--shard=1/2`).
