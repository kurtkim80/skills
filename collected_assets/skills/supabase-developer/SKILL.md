---
name: supabase-developer
description: Build and review full-stack applications with Supabase (PostgreSQL, Row Level Security, Auth, Storage, Realtime, and Edge Functions). Use when designing Supabase schemas, writing RLS policies, configuring SSR/client auth, storage buckets, or Edge Functions; use sql-optimization-skill for deep query tuning and database-migrations-skill for zero-downtime SQL rollouts.
---

# Supabase Developer

Design secure, performant full-stack Supabase backends with least-privilege Row Level Security (RLS), clean SSR authentication, and reproducible migrations.

## Inspect First

Before writing Supabase code or SQL, inspect:

- `supabase/config.toml`, existing `supabase/migrations/*.sql`, and `supabase/functions/`
- Installed `@supabase/supabase-js` / `@supabase/ssr` or mobile SDK versions in `package.json` / `pubspec.yaml`
- Environment variables (`SUPABASE_URL`, `SUPABASE_ANON_KEY` / publishable key, `SUPABASE_SERVICE_ROLE_KEY`) and hosting target (Next.js App Router, Vite, Flutter, etc.)
- Verify current Supabase client/SSR SDK conventions before writing auth middleware or cookie handlers.

## Core Principles & Security Invariants

1. **RLS Is Mandatory on Exposed Tables:** Enable `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` on every table in `public` (or any exposed schema). Never leave tables unprotected or rely solely on client-side filtering.
2. **Never Expose `service_role` to Clients:** Keep `service_role` keys strictly inside trusted server routes, background workers, or Edge Functions. Client bundles may only use the public `anon` / publishable key.
3. **Avoid Expensive Per-Row Auth Calls in RLS:** Wrap `auth.uid()` / `auth.jwt()` inside `(SELECT auth.uid())` so PostgreSQL evaluates it once per statement instead of per row, and always index columns referenced in RLS predicates (`user_id`, `org_id`).
4. **Separate `INSERT` / `UPDATE` / `DELETE` Policies Carefully:** Always provide explicit `WITH CHECK` clauses on `INSERT` and `UPDATE` policies so users cannot reassign ownership (`user_id`) or escalate tenant scope.
5. **Migration-First Schema Changes:** Author DDL, policies, indexes, and storage policies in timestamped migration files (`supabase migration new`) rather than ad-hoc dashboard edits.

See [rls-auth-edge-patterns.md](references/rls-auth-edge-patterns.md) for RLS policy templates, Next.js SSR auth setup, Storage bucket rules, and Edge Function conventions.

## Verification Checklist

- [ ] Every public table has RLS enabled and tested across `anon`, authenticated owner, and cross-tenant user roles
- [ ] All foreign keys and RLS filter columns (`user_id`, `tenant_id`) are indexed
- [ ] `service_role` key never appears in `NEXT_PUBLIC_*`, `VITE_*`, or mobile client builds
- [ ] TypeScript types regenerated (`supabase gen types typescript`) after schema changes

## Reference

Adapted for this repository's standards with reference to official Supabase documentation and `daffy0208/supabase-developer`.
