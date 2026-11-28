# Playwright Automation Recipes

> **Note:** For repositories using `@playwright/test`, prefer `test(...)` and `expect(...)` from `@playwright/test` in the project's test directory. Use standalone Node scripts under `/tmp/` only for quick ad-hoc verification.

## 1. Locator & Waiting Cheat Sheet

```javascript
// Resilient selectors (preferred order)
await page.getByRole('button', { name: 'Save' }).click();
await page.getByLabel('Email address').fill('test@example.com');
await page.locator('[data-testid="submit-button"]').click();
await page.getByText('Saved successfully').waitFor();

// State-based waiting (avoid fixed waitForTimeout)
await page.waitForURL('**/dashboard');
await page.waitForResponse((res) => res.url().includes('/api/') && res.ok());
```

## 2. Page Load, Console Errors & Responsive Sweep

```javascript
const { chromium } = require('playwright');

const TARGET_URL = process.env.TARGET_URL || 'http://localhost:3000';

(async () => {
  const browser = await chromium.launch({ headless: true });
  const page = await browser.newPage();
  const consoleErrors = [];

  page.on('console', (msg) => {
    if (msg.type() === 'error') consoleErrors.push(msg.text());
  });
  page.on('pageerror', (err) => consoleErrors.push(err.message));

  try {
    const viewports = [
      { name: 'desktop', width: 1440, height: 900 },
      { name: 'tablet', width: 768, height: 1024 },
      { name: 'mobile', width: 375, height: 667 },
    ];

    for (const vp of viewports) {
      await page.setViewportSize({ width: vp.width, height: vp.height });
      await page.goto(TARGET_URL, { waitUntil: 'networkidle', timeout: 15000 });
      await page.screenshot({ path: `/tmp/${vp.name}.png`, fullPage: true });
    }

    if (consoleErrors.length > 0) {
      console.error('Console/page errors:', consoleErrors);
      process.exitCode = 1;
    }
  } finally {
    await browser.close();
  }
})();
```

## 3. Login & Form Flow

```javascript
const { chromium } = require('playwright');

const TARGET_URL = process.env.TARGET_URL || 'http://localhost:3000';

(async () => {
  const browser = await chromium.launch({ headless: true });
  const page = await browser.newPage();

  try {
    await page.goto(`${TARGET_URL}/login`);
    await page.getByLabel(/email/i).fill('test@example.com');
    await page.getByLabel(/password/i).fill('password123');
    await page.getByRole('button', { name: /sign in|log in/i }).click();
    await page.waitForURL('**/dashboard', { timeout: 10000 });
  } finally {
    await browser.close();
  }
})();
```

## 4. File Upload & Long-Running Async Operations

```javascript
const path = require('path');

// File upload via filechooser event
const fileChooserPromise = page.waitForEvent('filechooser');
await page.getByRole('button', { name: /upload/i }).click();
const fileChooser = await fileChooserPromise;
await fileChooser.setFiles(path.join(__dirname, 'fixture.pdf'));
await page.getByTestId('upload-success').waitFor({ timeout: 30000 });

// Long-running job
await page.getByRole('button', { name: /analyze/i }).click();
await page.getByTestId('analysis-result').waitFor({ timeout: 60000 });
```

## 5. Broken Link Check

```javascript
const links = await page.locator('a[href^="http"]').all();
const broken = [];

for (const link of links) {
  const href = await link.getAttribute('href');
  try {
    const response = await page.request.head(href);
    if (!response.ok()) broken.push({ url: href, status: response.status() });
  } catch (err) {
    broken.push({ url: href, error: err.message });
  }
}
```
