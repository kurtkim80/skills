# Supabase RLS, SSR Auth & Edge Functions Reference

## 1. Performant RLS Policy Patterns

```sql
CREATE TABLE public.projects (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_projects_owner_id ON public.projects(owner_id);
ALTER TABLE public.projects ENABLE ROW LEVEL SECURITY;

CREATE POLICY "projects_select_own"
  ON public.projects FOR SELECT
  TO authenticated
  USING ((SELECT auth.uid()) = owner_id);

CREATE POLICY "projects_insert_own"
  ON public.projects FOR INSERT
  TO authenticated
  WITH CHECK ((SELECT auth.uid()) = owner_id);

CREATE POLICY "projects_update_own"
  ON public.projects FOR UPDATE
  TO authenticated
  USING ((SELECT auth.uid()) = owner_id)
  WITH CHECK ((SELECT auth.uid()) = owner_id);

CREATE POLICY "projects_delete_own"
  ON public.projects FOR DELETE
  TO authenticated
  USING ((SELECT auth.uid()) = owner_id);
```

## 2. SSR Authentication Checklist (e.g., Next.js App Router)

- Always call `supabase.auth.getUser()` (never trust `getSession()` alone) inside server code to validate the JWT against Supabase Auth.
- Use `@supabase/ssr` cookie adapters in middleware/proxy and server components so tokens refresh reliably.
- Validate user identity before querying or mutating data, even when RLS is active.

## 3. Storage Bucket Security

```sql
-- Restrict uploads to folder matching the authenticated user's UUID
CREATE POLICY "avatars_insert_own_folder"
  ON storage.objects FOR INSERT
  TO authenticated
  WITH CHECK (
    bucket_id = 'avatars'
    AND (storage.foldername(name))[1] = (SELECT auth.uid())::text
  );
```

- Prefer private buckets with `createSignedUrl` for sensitive user documents; validate MIME types and max file size at bucket configuration and upload boundaries.

## 4. Edge Functions

- Verify `Authorization` bearer tokens explicitly via `supabase.auth.getUser(token)` inside Deno Edge Functions when acting on behalf of a user.
- Validate webhook signatures (e.g. Stripe) using raw request body bytes before parsing JSON.
