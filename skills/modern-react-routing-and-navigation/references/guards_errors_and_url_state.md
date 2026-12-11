# Composed Route Guards, URL State & Route Accessibility

Routing in enterprise SPAs is both a **security boundary for UX flows** and a **state container**. Guards must compose cleanly without duplicating redirect logic, URL parameters must be validated at the boundary, and every route transition must remain accessible to keyboard and screen-reader users.

---

## 1. Composed Route Guards (Layout Guards & Loader Pipelines)

> [!WARNING]
> Client-side route guards are **UX protection only** — never a substitute for backend authorization. Every API endpoint must independently enforce authentication and RBAC on the server.

### Declarative Composed Layout Guards

Layer independent guard responsibilities using pathless layout routes (`<Outlet />`):

```tsx
// src/features/auth/routes/RequireAuthGuard.tsx
import { Navigate, Outlet, useLocation } from 'react-router';
import { useAuthSession } from '../hooks/useAuthSession';
import { buildSafeReturnTo } from '../../../shared/lib/safeRedirect';

export function RequireAuthGuard() {
  const session = useAuthSession();
  const location = useLocation();

  if (session.status === 'loading') {
    return (
      <div role="status" aria-live="polite" className="p-6 text-sm text-ink-600">
        Verifying session...
      </div>
    );
  }

  if (session.status === 'unauthenticated') {
    const returnTo = buildSafeReturnTo(`${location.pathname}${location.search}`);
    return <Navigate to={`/login?returnTo=${encodeURIComponent(returnTo)}`} replace />;
  }

  return <Outlet />;
}
```

```tsx
// src/features/auth/routes/RequirePermissionGuard.tsx
import { Outlet } from 'react-router';
import { useAuthSession, type Permission } from '../hooks/useAuthSession';
import { ForbiddenNotice } from '../../../shared/ui/ForbiddenNotice';

export function RequirePermissionGuard({ required }: { readonly required: Permission }) {
  const session = useAuthSession();
  if (session.status !== 'authenticated') {
    return null; // Handled by outer RequireAuthGuard
  }
  if (!session.user.permissions.includes(required)) {
    return <ForbiddenNotice missingPermission={required} />;
  }
  return <Outlet />;
}
```

### Composable Loader Guards (Pre-Render Short-Circuiting)

When routes preload data in `loader`, compose reusable guard functions so unauthorized routes never trigger protected API calls:

```typescript
import { redirect, type LoaderFunctionArgs } from 'react-router';

export type RouteGuard = (args: LoaderFunctionArgs) => Promise<Response | void> | Response | void;

export function composeGuards<T>(
  guards: readonly RouteGuard[],
  loader: (args: LoaderFunctionArgs) => Promise<T> | T,
) {
  return async (args: LoaderFunctionArgs): Promise<T | Response> => {
    for (const guard of guards) {
      const result = await guard(args);
      if (result instanceof Response) {
        return result;
      }
    }
    return loader(args);
  };
}

export const requireFeatureFlag = (flag: string): RouteGuard => () => {
  if (!isFeatureEnabled(flag)) {
    return redirect('/');
  }
};
```

### Open-Redirect Defense for `returnTo`

Never redirect blindly to `searchParams.get('returnTo')` (e.g., `//evil.com` or `https://evil.com` or `javascript:...`):

```typescript
// src/shared/lib/safeRedirect.ts
export function sanitizeReturnTo(raw: string | null, fallback = '/'): string {
  if (!raw) return fallback;
  // Must start with a single leading slash and must NOT be protocol-relative ("//") or contain backslashes
  if (!raw.startsWith('/') || raw.startsWith('//') || raw.includes('\\')) {
    return fallback;
  }
  try {
    const parsed = new URL(raw, window.location.origin);
    if (parsed.origin !== window.location.origin) {
      return fallback;
    }
    return `${parsed.pathname}${parsed.search}${parsed.hash}`;
  } catch {
    return fallback;
  }
}

export function buildSafeReturnTo(pathAndSearch: string): string {
  return sanitizeReturnTo(pathAndSearch, '/');
}
```

---

## 2. Typed URL State with Zod v4

Store shareable, bookmarkable view state (pagination, filters, sort order, active tab) in URL search params — never duplicated in `useState` synchronized via `useEffect`. Always parse search params through a resilient **Zod v4** schema using `.catch(...)` so tampered or outdated bookmarks degrade gracefully:

```typescript
import { useCallback } from 'react';
import { useSearchParams } from 'react-router';
import { z } from 'zod';

const invoiceFiltersSchema = z.object({
  page: z.coerce.number().int().min(1).catch(1),
  pageSize: z.coerce.number().int().min(10).max(100).catch(25),
  status: z.enum(['ALL', 'DRAFT', 'ISSUED', 'PAID']).catch('ALL'),
  sort: z.enum(['createdAt_desc', 'amount_desc', 'amount_asc']).catch('createdAt_desc'),
  q: z.string().max(100).catch(''),
});

export type InvoiceFilters = z.infer<typeof invoiceFiltersSchema>;

export function useInvoiceFilters() {
  const [searchParams, setSearchParams] = useSearchParams();

  const filters: InvoiceFilters = invoiceFiltersSchema.parse(
    Object.fromEntries(searchParams.entries()),
  );

  const updateFilters = useCallback(
    (patch: Partial<InvoiceFilters>) => {
      const next: InvoiceFilters = { ...filters, ...patch };
      const params = new URLSearchParams();
      if (next.page !== 1) params.set('page', String(next.page));
      if (next.pageSize !== 25) params.set('pageSize', String(next.pageSize));
      if (next.status !== 'ALL') params.set('status', next.status);
      if (next.sort !== 'createdAt_desc') params.set('sort', next.sort);
      if (next.q.trim() !== '') params.set('q', next.q.trim());
      setSearchParams(params, { replace: true });
    },
    [filters, setSearchParams],
  );

  return { filters, updateFilters } as const;
}
```

> [!IMPORTANT]
> Never place PII (emails, tax IDs, phone numbers, tokens) in URL path or query parameters — URLs leak into browser history, CloudFront access logs, proxy logs, and `Referer` headers.

---

## 3. Route-Change Focus Management & Announcements

Because SPAs update DOM content without a browser page reload, keyboard and screen-reader users lose orientation unless navigation explicitly manages focus and announcements:

1. **Move Focus to Main Landmark on Pathname Change**: Give `<main id="main-content" tabIndex={-1}>` programmatic focus (`ref.current?.focus({ preventScroll: true })`) whenever `location.pathname` changes (skipping initial mount so first-load autofocus isn't hijacked).
2. **Update `document.title`**: Every route sets a descriptive, unique title (`"Invoices — Acme Billing"`).
3. **Polite Live Region Announcement**: Maintain a visually hidden (`sr-only`) `aria-live="polite"` region in `AppShell` that announces the new route heading after navigation completes.
