---
name: core-web-vitals
description: Measure, diagnose, and optimize Core Web Vitals (LCP, INP, and CLS) for web applications to improve real-user speed, interactivity, and visual stability. Use when optimizing slow page loads, hero rendering, interaction latency, or layout shifts; use seo-optimizer for metadata/crawling/structured data and nextjs-full-audit for whole-project Next.js audits.
---

# Core Web Vitals

Diagnose and fix Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS) using real-user field data and reproducible lab traces.

## Inspect First

Before optimizing, inspect:

- Framework and rendering mode (`package.json`, Next.js App Router/Pages, Vite SPA, SSR/SSG)
- Available telemetry: CrUX / PageSpeed Insights field metrics (`p75`) vs Lighthouse / Chrome DevTools Performance trace
- Largest hero media, web fonts, third-party scripts, and hydration/bundle footprint

## Target Thresholds (`p75` Field Data)

| Metric  | Measures                             |      Good | Needs Improvement |     Poor |
| ------- | ------------------------------------ | --------: | ----------------: | -------: |
| **LCP** | Loading (largest viewport element)   |  <= 2.5 s |         2.5–4.0 s |  > 4.0 s |
| **INP** | Responsiveness (all interactions)    | <= 200 ms |        200–500 ms | > 500 ms |
| **CLS** | Visual stability (unexpected shifts) |   <= 0.10 |         0.10–0.25 |   > 0.25 |

## Optimization Workflow

1. **Measure Field Before Guessing:** Identify whether the issue affects mobile, desktop, or specific templates; treat `p75` CrUX/RUM data as truth over single-run local Lighthouse scores.
2. **Fix LCP Across All Four Sub-Parts:** Optimize TTFB (caching/CDN/streaming), eliminate render-blocking CSS/JS, ensure the LCP resource is discoverable in initial HTML (`fetchpriority="high"`, never `loading="lazy"` on hero images), and avoid client-side fetch waterfalls before rendering hero content.
3. **Fix INP Across Input Delay, Processing, and Presentation:** Break up long tasks (> 50 ms) with `scheduler.yield()` or `startTransition`, trim hydration/third-party script overhead, debounce heavy input handlers cleanly, and avoid forced synchronous layouts/reflows inside event callbacks.
4. **Eliminate CLS:** Always set explicit `width`/`height` or CSS `aspect-ratio` on media/embeds, reserve space for async banners/ads/skeletons, use `font-display: swap` or `optional` with size-adjusted fallback metrics, and animate only `transform` and `opacity`.

See [cwv-diagnostics.md](references/cwv-diagnostics.md) for LCP/INP/CLS diagnostic snippets and common framework fixes.

## Verification Checklist

- [ ] Re-captured Chrome DevTools Performance trace or Lighthouse/PSI run after edits (throttled mobile profile)
- [ ] Hero LCP image is present in initial SSR HTML with `fetchpriority="high"` and no lazy loading
- [ ] No main-thread long tasks (> 50 ms) during key user interactions (filters, menus, forms)
- [ ] Zero layout shift on font load, image decode, and dynamic state transitions

## Reference

Adapted for this repository's standards with reference to web.dev Core Web Vitals guidance and `davila7/core-web-vitals`.
