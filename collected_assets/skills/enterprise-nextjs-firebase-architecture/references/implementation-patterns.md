# Next.js + Firebase Implementation Patterns

## 1. Core Dependencies

```bash
npm install next react react-dom @tanstack/react-query @tanstack/react-query-devtools zustand axios tailwindcss framer-motion @radix-ui/react-icons lucide-react next-intl react-hook-form @hookform/resolvers zod firebase
```

## 2. Standard Node.js Auth (`src/lib/firebase-admin.ts` & `withAuth`)

```typescript
import * as admin from 'firebase-admin';
import { NextRequest, NextResponse } from 'next/server';

if (!admin.apps.length) {
  admin.initializeApp({
    credential: admin.credential.cert({
      projectId: process.env.FIREBASE_PROJECT_ID,
      clientEmail: process.env.FIREBASE_CLIENT_EMAIL,
      privateKey: process.env.FIREBASE_PRIVATE_KEY?.replace(/\\n/g, '\n'),
    }),
  });
}

export const adminAuth = admin.auth();
export const adminDb = admin.firestore();

export async function withAuth(
  request: NextRequest,
  handler: (uid: string) => Promise<NextResponse | Response>,
) {
  const sessionCookie = request.cookies.get('session')?.value;
  if (!sessionCookie) {
    return NextResponse.json(
      { success: false, error: 'Unauthorized' },
      { status: 401 },
    );
  }

  try {
    const decodedClaims = await adminAuth.verifySessionCookie(
      sessionCookie,
      true,
    );
    return handler(decodedClaims.uid);
  } catch {
    return NextResponse.json(
      { success: false, error: 'Unauthorized' },
      { status: 401 },
    );
  }
}
```

## 3. Edge-Compatible Auth Notes

When deploying strictly to Edge runtimes without Node.js core modules:

1. `getUidFromSessionFast`: Reads the `session` cookie JWT payload in `middleware.ts` solely for routing redirects.
2. `getUidFromSession` + `verifySignature`: Fetches Google JWKS (`https://www.googleapis.com/service_accounts/v1/jwk/securetoken@system.gserviceaccount.com`) and validates signatures with `crypto.subtle`.
3. Wrap protected API handlers in `withAuth` and admin handlers in `withAdminAuth` (querying user roles via Firestore REST API if `firebase-admin` is unavailable).

## 4. React Query + Centralized API Client

```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { api } from '@/lib/api';

export function useGetProjects() {
  return useQuery({
    queryKey: ['projects'],
    queryFn: async () => {
      const response = await api.get('/api/projects');
      return response.data;
    },
  });
}

export function useCreateProject() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: async (payload: { title: string }) => {
      const response = await api.post('/api/projects', payload);
      return response.data;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['projects'] });
    },
  });
}
```

### Interceptor Checklist (`src/lib/api.ts`)

- Attach `config.__monitoringStartedAt` in the `request` interceptor.
- Report failed or slow (`> 2000ms`) requests to `/api/monitoring/client`.
- Handle `responseType === 'stream'` errors by draining the stream before parsing JSON error bodies.
- Trigger user-facing error toasts globally except for explicitly handled error codes (e.g., `RATE_LIMIT`).

## 5. Firestore Rules Baseline

```text
allow read, update: if isAuthenticated() && request.auth.uid in resource.data.memberIds;
```

- Wrap rules with `isAuthenticated()` and ownership checks (`request.auth.uid == userId`).
- Public `create` collections (e.g., waitlists) must enforce `hasOnly()`, type, and length checks and deny `read` / `update`.

## 6. Tailwind HSL Design Tokens (`src/app/globals.css`)

```css
@layer base {
  :root {
    --surface-base: 38 30% 96%;
    --surface-elevated: 36 20% 91%;
    --brand-primary: 240 100% 58%;

    --neutral-50: 0 0% 97%;
    --neutral-500: 0 0% 2%;
    --neutral-900: 0 0% 0.6%;
    --neutral-950: 0 0% 0.3%;
  }

  .dark {
    --surface-base: 0 0% 2%;
    --surface-elevated: 240 6.2% 6.3%;
  }
}
```

- Pair dark industrial surface tokens (`surface-base`, `surface-elevated`) with soft light-mode palettes, `Space Grotesk` display headings, `JetBrains Mono` for data-dense UI, `.glass-effect` (`backdrop-filter: blur(10px)`), and `prefers-reduced-motion`-safe micro-animations.
