Playwright + Cursor Integration Guide
=====================================
This guide shows how to set up Playwright tests and use the Cursor editor to
generate, run, and maintain them.

1) Prerequisites
----------------
- Node.js 18+ and npm
- Git
- Cursor editor installed

2) Install Playwright
---------------------
Option A: scaffolding
  npx playwright@latest init

Option B: manual
  npm init -y
  npm i -D @playwright/test
  npx playwright install

3) Minimal project layout
-------------------------
  playwright.config.ts
  tests/
    smoke.spec.ts

4) Example config (TypeScript)
------------------------------
```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  ],
  reporter: [['html', { open: 'never' }]],
});
```

5) Example test
---------------
```ts
import { test, expect } from '@playwright/test';

test('homepage loads', async ({ page }) => {
  await page.goto('/');
  await expect(page.getByRole('heading', { name: 'Home' })).toBeVisible();
});
```

6) Using Cursor with Playwright
-------------------------------
- Generate tests:
  - Create a new test file and ask Cursor: "Generate a Playwright test for ..."
  - Prefer stable selectors: data-testid and ARIA roles.
- Record flows:
  - npx playwright codegen http://localhost:3000
  - Paste generated code into tests and refactor with Cursor.
- Debug:
  - PWDEBUG=1 npx playwright test tests/smoke.spec.ts
  - npx playwright show-report
- Maintain tests:
  - Highlight failing code and use Cursor "Fix" to propose changes.
  - Add helpers or page objects as the suite grows.

7) CI example (GitHub Actions)
------------------------------
```yaml
name: e2e
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report
```

8) Tips
-------
- Add data-testid attributes to avoid flaky selectors.
- Run tests with --project=chromium for faster local runs.
- Use trace: 'on-first-retry' to debug flakiness.
