# Mobile ASO, Lifecycle Messaging & Campaign Playbooks

> Verify current App Store Connect and Google Play Console character limits and review guidelines before publishing metadata.

## 1. App Store Optimization (ASO) Execution

### Metadata Limits & Structure

- **iOS Title (30 chars max):** Primary high-volume keyword + brand.
- **iOS Subtitle (30 chars max):** Secondary keyword + core value statement.
- **Google Play Title (30 chars) / Short Description (80 chars):** Clear value hook + core keywords.
- **First 3 Lines of Description (~80% never tap "Read more"):**
  - Line 1: Primary problem solved
  - Line 2: Key differentiator
  - Line 3: Social proof or direct CTA

### Screenshots & Preview Video

- **Screenshot 1:** Primary benefit headline + hero UI.
- **Screenshot 2:** Core workflow in action.
- **Screenshot 3:** Social proof (ratings, user quote, press).
- **Screenshots 4–6:** Secondary features / key use cases.
- **App Preview Video (15–30s):** Hook in first 3 seconds (autoplay is muted), include captions, skip slow logo intros.

### Review Management

- Prompt for ratings immediately after a user completes a meaningful success moment.
- Respond to 1–3 star reviews within 24–48 hours addressing the specific issue.

## 2. Launch & Beta Tactics

- **TestFlight / Internal Beta:** Recruit ICP users (not just friends), send weekly changelog notes, and use beta telemetry to fix onboarding drop-off before launch.
- **Product Hunt:** Launch Tuesday–Thursday with a concise tagline, demo GIF/video, maker comment, and coordinated waitlist/community outreach.

## 3. Lifecycle Messaging (Push & Email)

### Push Notification Rules

- Lead with concrete user value (`"Your weekly report is ready."`, `"3 tasks due today."`) — never vague guilt/hype (`"We miss you! Come back!"`).
- Segment by user behavior: Onboarding (Days 1, 3, 7), Re-engagement (7+ days inactive), Feature launch, Transactional, Win-back (30+ days inactive).

### Mobile Email Sequences

- **Onboarding (Days 1, 3, 7, 14):** Welcome + single immediate action → core feature tip → social proof → trial expiry check-in.
- **Trial-to-Paid:** 7 days prior (recap value gained) → 3 days prior (annual plan option) → expiry day (clear upgrade CTA).
- **Re-engagement:** Highlight concrete improvements since last visit with one deep-linked CTA.

## 4. Channel Tone & Creative Refresh Cadence

| Channel           | Tone                           | Refresh Cadence                            |
| ----------------- | ------------------------------ | ------------------------------------------ |
| Store listing     | Clear, benefit-focused         | Quarterly or on major UI updates           |
| Push notification | Direct, immediate, value-first | Monthly template & copy A/B tests          |
| Paid social ads   | Hook-first, problem-aware      | Every 2–3 weeks to prevent fatigue         |
| Email             | Personal, actionable           | Every 6 months or if open rates drop > 20% |

## 5. Attribution & Reporting Cadence

- **Required on every link:** `utm_source`, `utm_medium`, `utm_campaign`, plus deep link routing into the relevant screen.
- **Daily:** CPI, installs, crash-free rate, Day-1 activation/retention.
- **Weekly:** Channel CAC/ROAS, ASO keyword ranking shifts.
- **Monthly:** Cohort LTV, trial-to-paid conversion (target > 15%), MRR growth.
