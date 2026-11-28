# QA Audit Checklists, Probes & Report Templates

## 1. Browser Check Probes (Playwright / Browser Automation)

### Console & Secret Exposure Scan

```typescript
page.on('console', (msg) => {
  if (msg.type() === 'error') console.error('CONSOLE ERROR:', msg.text());
});

const html = await page.content();
const secretPatterns = [
  /AKIA[0-9A-Z]{16}/g,
  /sk_live_[a-zA-Z0-9]{24,}/g,
  /eyJ[a-zA-Z0-9_-]*\.eyJ[a-zA-Z0-9_-]*\./g,
];
for (const pattern of secretPatterns) {
  const matches = html.match(pattern);
  if (matches) console.error('CRITICAL: Potential secret exposed in HTML');
}
```

### Auth & Authorization Boundary Check

- Visit protected routes (`/dashboard`, `/settings`, `/admin`) in a fresh unauthenticated context and verify redirect (`302`/`307`) or `401`/`403`.
- Log in as a standard user and verify admin endpoints/routes deny access (`403`).
- Log out and confirm session cookies/tokens are invalidated and protected routes reject reuse.

### XSS & SQL Injection Resilience

- Test representative inputs with benign reflection probes (`<script>alert("XSS")</script>`, `<img src=x onerror=alert("XSS")>`) and verify proper output encoding / CSP blocking without script execution.
- Test parameterized query boundaries against malformed/SQL-meta inputs (`' OR '1'='1`, `'; --`) in staging/test environments only — never run destructive payloads against production data.

### Security Headers, Performance & Accessibility

```typescript
const start = Date.now();
const response = await page.goto(url, { waitUntil: 'networkidle' });
const loadTime = Date.now() - start;
const headers = response?.headers() ?? {};

for (const required of [
  'content-security-policy',
  'x-frame-options',
  'strict-transport-security',
]) {
  if (!headers[required]) console.warn(`MEDIUM: Missing header ${required}`);
}
if (loadTime > 10000) console.warn(`HIGH: Load time ${loadTime}ms (>10s)`);
else if (loadTime > 3000) console.warn(`MEDIUM: Load time ${loadTime}ms (>3s)`);

const missingAlt = await page.evaluate(() =>
  Array.from(document.images)
    .filter((img) => !img.alt)
    .map((img) => img.src),
);
```

## 2. Individual Finding Template

```markdown
## Finding #[N]: [Short Title]

**Severity:** [CRITICAL | HIGH | MEDIUM | LOW]
**Component / Route:** [Login, Checkout, /settings...]
**Category:** [Security | Functionality | UX | Performance | Accessibility]

### Description

[Clear summary of the defect]

### Reproduction Steps

1. [Step 1]
2. [Step 2]
3. [Observed failure]

### Expected vs. Actual Behavior

- **Expected:** [Expected outcome]
- **Actual:** [Observed outcome + console/network evidence]

### Recommendation

[Specific fix and verification step]
```

## 3. Final QA Report Template

```markdown
# QA Test Report — [Application Name]

**Date:** [YYYY-MM-DD]
**Phase:** [1 | 2 | 3]
**Target URL:** [URL]

## Summary

- Total Findings: [N] (Critical: [N], High: [N], Medium: [N], Low: [N])
- **Recommendation:** [GO | NO-GO | CONDITIONAL GO]

## Findings by Severity

### Critical / High

### Medium / Low

## Scope

- **Tested:** [Routes / flows verified]
- **Untested:** [Areas skipped or blocked]
```
