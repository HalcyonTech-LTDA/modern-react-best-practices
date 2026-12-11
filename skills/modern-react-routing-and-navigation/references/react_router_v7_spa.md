# React Router v7 SPA Architecture (`createBrowserRouter`)

React Router v7 consolidates routing under the single `react-router` package. For static Vite 8+ SPAs hosted on object storage and CDNs (such as S3 + CloudFront), standardize on **Data Mode** (`createBrowserRouter` + `RouterProvider`).

> [!NOTE]
> **Data Mode vs. Framework Mode Boundary**: Use **Data Mode (`createBrowserRouter`)** for client-rendered SPAs deployed to static hosting (S3/CloudFront, Nginx, Netlify static). Only adopt React Router v7 **Framework Mode** (`react-router.config.ts`, `@react-router/dev`) when you intentionally run a Node/edge SSR server or static prerendering build pipeline. Never mix Framework-only server exports (`loader` accessing Node secrets/DBs) into a browser-only SPA.

---

## 1. Per-Route `lazy` Code-Splitting & Tree Structure

Keep the root shell bundle minimal. Load feature routes lazily so each route's `Component`, `loader`, and `ErrorBoundary` live in an isolated Vite chunk:

```tsx
// src/app/router.tsx
import { createBrowserRouter } from 'react-router';
import { AppShell } from './AppShell';
import { RootErrorBoundary } from './RootErrorBoundary';
import { RequireAuthGuard } from '../features/auth/routes/RequireAuthGuard';
import { RequirePermissionGuard } from '../features/auth/routes/RequirePermissionGuard';

export const router = createBrowserRouter([
  {
    path: '/',
    Component: AppShell,
    ErrorBoundary: RootErrorBoundary,
    children: [
      {
        index: true,
        lazy: () => import('../features/dashboard/routes/DashboardRoute'),
      },
      {
        path: 'login',
        lazy: () => import('../features/auth/routes/LoginRoute'),
      },
      {
        // Composed Authentication Guard Layout
        Component: RequireAuthGuard,
        children: [
          {
            path: 'invoices',
            children: [
              {
                index: true,
                lazy: () => import('../features/billing/routes/InvoicesListRoute'),
              },
              {
                path: ':invoiceId',
                lazy: () => import('../features/billing/routes/InvoiceDetailRoute'),
              },
            ],
          },
          {
            // Composed RBAC Guard Layout nested inside Auth Guard
            element: <RequirePermissionGuard required="billing:admin" />,
            children: [
              {
                path: 'settings/billing',
                lazy: () => import('../features/billing/routes/BillingSettingsRoute'),
              },
            ],
          },
        ],
      },
      {
        path: '*',
        lazy: () => import('./NotFoundRoute'),
      },
    ],
  },
]);
```

### Route Module Contract (`Component`, `loader`, `ErrorBoundary`)

Export React Router v7's canonical named symbols directly from each lazy route file so Vite/Rolldown tree-shakes cleanly:

```tsx
// src/features/billing/routes/InvoiceDetailRoute.tsx
import { useLoaderData, type LoaderFunctionArgs } from 'react-router';
import { z } from 'zod';
import { queryClient } from '../../../shared/api/queryClient';
import { invoiceDetailQueryOptions } from '../api/billingQueries';
import { InvoiceDetailPage } from '../components/InvoiceDetailPage';
import { RouteErrorCard } from '../../../shared/ui/RouteErrorCard';

const paramsSchema = z.object({
  invoiceId: z.uuid(),
});

export async function loader({ params, request }: LoaderFunctionArgs) {
  const parsed = paramsSchema.safeParse(params);
  if (!parsed.success) {
    throw new Response('Invalid invoice identifier', { status: 400 });
  }
  // Warm TanStack Query cache with AbortSignal tied to router navigation cancellation
  await queryClient.ensureQueryData({
    ...invoiceDetailQueryOptions(parsed.data.invoiceId),
  });
  // Note: request.signal aborts automatically if the user navigates away mid-load
  if (request.signal.aborted) {
    return null;
  }
  return { invoiceId: parsed.data.invoiceId };
}

export function Component() {
  const data = useLoaderData<typeof loader>();
  if (!data) return null;
  return <InvoiceDetailPage invoiceId={data.invoiceId} />;
}

export function ErrorBoundary() {
  return <RouteErrorCard scope="Invoice details" fallbackTo="/invoices" />;
}
```

---

## 2. Granular `errorElement` / `ErrorBoundary` Isolation

Never let an unhandled route loader error or component crash wipe out the application shell. Handle both HTTP-style thrown `Response` errors (`isRouteErrorResponse`) and unexpected JavaScript exceptions:

```tsx
import { isRouteErrorResponse, Link, useRouteError } from 'react-router';

interface RouteErrorCardProps {
  readonly scope: string;
  readonly fallbackTo: string;
}

export function RouteErrorCard({ scope, fallbackTo }: RouteErrorCardProps) {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    const heading =
      error.status === 404
        ? `${scope} not found`
        : error.status === 403
          ? 'Access denied'
          : `Unable to load ${scope} (${error.status})`;

    return (
      <section role="alert" className="mx-auto max-w-lg rounded-xl border border-surface-200 p-6">
        <h1 className="text-xl font-semibold text-ink-900">{heading}</h1>
        <p className="mt-2 text-sm text-ink-700">
          {typeof error.data === 'string' ? error.data : error.statusText}
        </p>
        <Link
          to={fallbackTo}
          className="mt-4 inline-flex min-h-10 items-center rounded-md bg-brand-600 px-4 text-sm font-medium text-white"
        >
          Return to safety
        </Link>
      </section>
    );
  }

  return (
    <section role="alert" className="mx-auto max-w-lg rounded-xl border border-danger-200 p-6">
      <h1 className="text-xl font-semibold text-danger-900">Something went wrong</h1>
      <p className="mt-2 text-sm text-danger-800">
        An unexpected error prevented loading {scope.toLowerCase()}.
      </p>
      <Link
        to={fallbackTo}
        className="mt-4 inline-flex min-h-10 items-center rounded-md bg-danger-700 px-4 text-sm font-medium text-white"
      >
        Go back
      </Link>
    </section>
  );
}
```

---

## 3. Navigation UX: Pending State, Scroll Restoration & View Transitions

- **Pending Feedback**: Read `const navigation = useNavigation()` inside `AppShell` to display a subtle top progress bar when `navigation.state === 'loading'` (avoiding jarring full-page spinners on fast cache-warm transitions).
- **Scroll Restoration**: Mount `<ScrollRestoration />` once inside `AppShell` so back/forward browser navigation restores scroll positions natively.
- **View Transitions**: Opt into smooth native View Transitions on `<Link to="..." viewTransition>` while respecting `prefers-reduced-motion` in CSS (`@media (prefers-reduced-motion: reduce) { ::view-transition-group(*) { animation: none !important; } }`).
- **Bootstrap Mount**: Provide `HydrateFallback` (lightweight shell skeleton) on the root route so initial lazy chunk resolution renders cleanly without layout flash.
