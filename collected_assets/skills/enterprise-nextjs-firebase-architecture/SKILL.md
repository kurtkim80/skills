---
name: enterprise-nextjs-firebase-architecture
description: Architectural blueprint for scalable Next.js App Router applications built with Firebase, Edge-compatible or Node.js session auth, Feature-Sliced Design, React Query, Zustand, and Tailwind CSS. Use when scaffolding or refactoring a Next.js + Firebase application on this stack; use nextjs-design-patterns for general Next.js apps without Firebase.
---

# Enterprise Next.js + Firebase Architecture

Architectural blueprint and conventions for Next.js App Router applications backed by Firebase. When working inside an existing codebase, respect established project conventions unless a change yields a clear benefit.

## 1. Core Technology Stack

- **Framework:** Next.js App Router (Server Components, Server Actions, Route Handlers) with TypeScript (`strict: true`).
- **Styling:** Tailwind CSS + Radix UI (or Base UI) primitives + optional motion library.
- **State:** Zustand (client/UI state with `persist` + `partialize`) and `@tanstack/react-query` (server state, caching, retries).
- **Forms & Validation:** React Hook Form + Zod (`@hookform/resolvers`).
- **Backend Services:** Firebase Client SDK + either Edge JWT verification or `firebase-admin` on Node.js runtimes.
- **Localization:** `next-intl` (cookie-based locale header injection to keep URLs clean when localized routes are not desired).

## 2. Feature-Sliced Directory Layout

Decouple domain features from shared primitives:

```text
src/
├── app/             # App Router routes, route groups (e.g., (admin)), layouts
├── components/      # Shared domain-agnostic UI primitives
├── constant/        # App-wide constants
├── features/        # Domain-isolated modules: components, context, hooks, lib, services, utils
├── hooks/           # Global hooks
├── i18n/            # Localization setup
├── lib/             # Shared configs & wrappers (api client, firebase, auth)
├── providers/       # Global context providers
├── store/           # Global Zustand stores
├── styles/          # globals.css and Tailwind base
└── types/           # Global TypeScript definitions
```

## 3. Authentication Strategy (Edge vs. Node.js)

Choose the auth path matching the deployment runtime:

- **Edge Runtime (no `firebase-admin`):** Use fast cookie payload decode in `middleware.ts` solely for routing redirects (`getUidFromSessionFast`), and strict cryptographic verification against Google JWKS (`crypto.subtle`) inside API wrappers (`withAuth`).
- **Node.js Runtime (`firebase-admin`):** Initialize `adminAuth` / `adminDb` once and verify session cookies via `adminAuth.verifySessionCookie(sessionCookie, true)` in `withAuth`.

## 4. Data Fetching, Security Rules & Middleware

- **API & React Query:** Route client fetches through a centralized API client (with timing/error interceptors and stream error handling) wrapped in per-feature React Query hooks (`useQuery`, `useMutation` with cache invalidation).
- **Firestore Security Rules:** Enforce auth, ownership (`request.auth.uid == userId`), membership (`request.auth.uid in resource.data.memberIds`), and strict `hasOnly()` / type / size validation on public `create` endpoints.
- **Middleware (`src/middleware.ts`):** Skip `/_next/` and static assets immediately, return `401` on unauthorized protected `/api/*` calls, redirect unauthenticated page hits, and forward `X-NEXT-INTL-LOCALE` from `NEXT_LOCALE`.

## 5. Admin Isolation, State & AI Streaming

- **Isolated Admin Layer:** Place admin routes in `src/app/(admin)` with separate layout, server-side role check (`requireAdminPageAccess`), and `withAdminAuth` API wrapper.
- **Zustand Persistence:** Always use `partialize` inside `persist` to exclude transient flags (`loading`, `error`) from `localStorage`.
- **Server-Side AI Streaming:** Normalize provider streams behind a unified SSE helper (`createAIStreamingResponse`) and record TTFB/duration telemetry.

## Implementation Reference

For complete code templates (`firebase-admin.ts`, `withAuth`, React Query + Axios hooks, Tailwind HSL theme tokens, and glassmorphic utilities), see [references/implementation-patterns.md](references/implementation-patterns.md).
