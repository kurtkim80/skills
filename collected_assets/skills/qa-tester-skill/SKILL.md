---
name: qa-tester-skill
description: Systematically audit web applications for functional bugs, security issues, responsiveness, performance, and accessibility with CRITICAL/HIGH/MEDIUM/LOW severity triage and structured QA reports. Use for pre-launch QA audits and test-phase checklists; use playwright-skill for writing Playwright automation scripts and nextjs-full-audit for Next.js codebase audits.
---

# QA Tester Skill — Structured Web Audit & Triage

Systematically test running web applications across functionality, security, responsiveness, performance, and accessibility, and report findings with reproducible steps and severity triage.

When writing Playwright automation scripts for these checks, pair with `playwright-skill`.

## 1. Critical Stop Protocol

If any of the following occurs, **halt broad feature testing and escalate immediately**:

- Server crash or failure to boot
- Database connection failure or data corruption/loss
- Secrets, private API keys, or tokens exposed in client HTML/JS/storage
- Authentication or authorization bypass (protected/admin routes accessible unauthenticated or by wrong role)
- Active XSS or SQL injection execution

## 2. Audit Phases

| Phase       | Stage             | Focus                                                                                                                           |
| ----------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Phase 1** | MVP / Smoke       | Boot & console errors, navigation integrity, primary user flows, exposed-secret check, mobile viewport overflow                 |
| **Phase 2** | Beta / Pre-Launch | Auth/authz boundaries, XSS & injection resilience, security headers (CSP, HSTS, X-Frame-Options), load latency, alt/a11y basics |
| **Phase 3** | Production-Ready  | Edge cases, concurrent/error recovery, cross-viewport & stress validation, final go/no-go sign-off                              |

## 3. Severity Classification

- **CRITICAL (Stop & Block Release):** App crash, DB failure, auth bypass, exposed secrets, SQLi, data loss.
- **HIGH (Urgent Fix):** Broken core feature, XSS/CSRF, login broken for segment, missing HTTPS enforcement.
- **MEDIUM (Document & Track):** Broken secondary flow, slow load (`> 3s`), missing security header, missing input validation, major layout misalignment.
- **LOW (Backlog):** Typos, minor contrast/alignment polish, missing tooltips, non-blocking warnings.

## 4. Checklists, Security Probes & Report Templates

For executable browser security/perf/a11y check snippets, individual finding templates, and the Go/No-Go final QA report format, see [references/audit-templates.md](references/audit-templates.md).

## 5. Evidence Rule

Report only issues actually observed during testing, including exact URL/route, reproduction steps, expected vs. actual behavior, and console/network evidence. Never extrapolate untested pages as passing.
