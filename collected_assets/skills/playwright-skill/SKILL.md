---
name: playwright-skill
description: Browser automation and E2E testing with Playwright. Use when writing Playwright scripts, automating browser interactions, validating user flows, checking responsive viewports, or testing uploads/logins; use qa-tester-skill for structured multi-phase QA audits and severity reporting.
---

# Playwright Skill — Browser Automation & E2E Scripting

Write reliable, non-flaky Playwright browser automation and E2E test scripts grounded in actual application routes and selectors.

## Inspect First

Before writing tests, inspect `package.json` (and `playwright.config.*` if present) to verify whether `@playwright/test` or standalone `playwright` is installed, what test directory/conventions the project uses, and which dev server script/port applies.

## Core Principles

1. **Prefer resilient locators:** Use `getByRole`, `getByLabel`, `getByText`, and `data-testid` before fragile CSS/XPath selectors.
2. **Wait on state, not arbitrary time:** Use `waitForURL`, `waitForResponse`, `waitForLoadState`, or web-first `expect(locator).toBeVisible()` assertions instead of fixed `waitForTimeout` sleeps.
3. **Keep ad-hoc scripts clean:** For one-off diagnostic scripts against a running dev server, write temporary files under `/tmp/playwright-test-*.js` (or clean up after running) rather than polluting the repository. For persistent test suites, follow the project's existing test layout.
4. **Always clean up & handle failures:** Wrap standalone browser runs in `try { ... } finally { await browser.close() }` and parameterize `TARGET_URL`.

## Workflow for Ad-Hoc Verification

1. **Detect or start the target server** (check listening ports or project `dev` script).
2. **Check console & network errors** alongside functional assertions so silent runtime failures are caught immediately.
3. **Test key viewports** (Desktop `1440×900`, Tablet `768×1024`, Mobile `375×667`) when layout/responsiveness matters.

## Automation Recipes

For copy-ready standalone Playwright scripts (page load & screenshots, form submission, login flow, multi-viewport responsive sweep, broken link check, console error monitoring, file upload, and long-running async flows), see [references/recipes.md](references/recipes.md).
