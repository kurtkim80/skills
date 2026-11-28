---
name: zustand
description: Design, structure, and test client-side state management in React and Next.js applications using Zustand stores, slices, selectors, and middleware. Use when creating or refactoring Zustand stores, selectors, or client UI state; do not use for server/async caching (use TanStack Query or Server Components), and use nextjs-design-patterns for overall Next.js boundaries.
---

# Zustand State Management

Structure clean, render-efficient, type-safe Zustand stores for client-side UI and workflow state without duplicating server state.

## Inspect First

Before writing or refactoring stores, inspect:

- Installed `zustand` version in `package.json` (v4 vs v5 `useShallow` / `create` signatures)
- Existing store files, persistence conventions (`localStorage`, `sessionStorage`), and Next.js SSR / hydration setup
- Server-state layer (TanStack Query, SWR, Server Components) so server entities are not needlessly mirrored in Zustand

## Core Principles & Workflow

1. **Keep Client & Server State Separate:** Store UI state (selected IDs, modal/drawer open states, multi-step wizard drafts, local preferences) in Zustand. Leave remote API cache, pagination, and background revalidation to Server Components or TanStack Query.
2. **Subscribe Granularly With Selectors:** Never call `useStore()` without a selector in components—subscribe to atomic fields (`useStore((s) => s.activeTab)`) or wrap multi-field object/array selectors with `useShallow` to prevent unnecessary re-renders.
3. **Slice Pattern for Medium/Large Stores:** Split complex stores into domain slices (`StateCreator<BoundStore, [], [], SliceType>`) combined into a single store when cross-slice coordination is needed, or keep independent feature stores separate.
4. **Safe Next.js / SSR Usage:** Avoid reading `window`/`localStorage` synchronously during initial render when using `persist` middleware; create per-request stores via React Context when SSR state isolation is required.
5. **Co-locate Actions & Reset Logic:** Define actions inside the store (not mutating from arbitrary components), keep immutable updates clean (or use `immer` middleware consistently where nested updates are heavy), and provide an explicit `reset()` action for tests and sign-out flows.

See [store-patterns.md](references/store-patterns.md) for TypeScript slices, `useShallow` selectors, SSR-safe `persist`, and unit testing patterns.

## Verification Checklist

- [ ] Components select minimal slices or use `useShallow` (no bare `useStore()` subscriptions)
- [ ] Server-fetched data is not duplicated into Zustand without a clear offline/drafting need
- [ ] `persist` hydration handled safely without React hydration mismatch errors in SSR
- [ ] Store actions and state resets covered by unit tests

## Reference

Adapted for this repository's standards with reference to official Zustand documentation and community store patterns (`lobehub/zustand`).
