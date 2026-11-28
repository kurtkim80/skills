# Core Web Vitals Diagnostics & Code Fixes

## 1. Identifying LCP Element & Sub-Parts

Decompose LCP into four phases:

1. **TTFB (~40% budget):** Server response, redirects, CDN/edge caching.
2. **Resource Load Delay (< 10%):** Time until browser discovers `<img src>` or CSS `url()`. Fix by keeping LCP `<img>` in initial HTML (not JS-injected) and adding `fetchpriority="high"`.
3. **Resource Load Time:** Compress with AVIF/WebP, responsive `srcset`/`sizes`, and CDN delivery.
4. **Element Render Delay (< 10%):** Render-blocking `<script>`/`<link rel="stylesheet">` or client hydration gating visibility.

```html
<!-- Hero LCP image: discoverable, prioritized, dimension-locked -->
<img
  src="/images/hero.webp"
  srcset="/images/hero-640.webp 640w, /images/hero-1280.webp 1280w"
  sizes="(max-width: 768px) 100vw, 1280px"
  width="1280"
  height="720"
  fetchpriority="high"
  decoding="async"
  alt="Product overview"
/>
```

## 2. Yielding Main Thread for INP

```ts
export async function yieldToMain(): Promise<void> {
  if (
    'scheduler' in globalThis &&
    typeof (globalThis as { scheduler?: { yield?: () => Promise<void> } })
      .scheduler?.yield === 'function'
  ) {
    return (
      globalThis as { scheduler: { yield: () => Promise<void> } }
    ).scheduler.yield();
  }
  return new Promise((resolve) => setTimeout(resolve, 0));
}

// Break up large synchronous loops during UI updates
for (let i = 0; i < items.length; i++) {
  processItem(items[i]);
  if (i % 50 === 0) await yieldToMain();
}
```

- Avoid reading layout properties (`offsetHeight`, `getBoundingClientRect()`) immediately after DOM writes inside loops (layout thrashing).
- Defer non-critical third-party scripts (analytics, chat widgets) until idle or user interaction.

## 3. Preventing CLS

- Reserve container height for dynamic slots (`min-height` matching loaded component height).
- Never prepend banners, cookie bars, or validation alerts above already-painted content without reserved space or overlay positioning.
- Use `transform: translateY(...)` / `scale(...)` instead of animating `top`, `left`, `width`, `height`, or `margin`.
