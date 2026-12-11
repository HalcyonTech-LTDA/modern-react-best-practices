# TanStack Query v5, `AbortSignal` & Cache/Memory Lifecycle

TanStack Query v5 is the canonical server-state manager for modern React SPAs. Production reliability depends on deterministic `queryKey` factories, request cancellation via `AbortSignal`, and explicit governance of `QueryCache` and `MutationCache` memory.

---

## 1. `queryKey` Factories & `queryOptions()`

Never inline ad-hoc string arrays (`['invoices', id]`) across components. Colocate a typed **key factory** and **`queryOptions()`** definitions inside each feature's `api/` folder so `useQuery`, `useSuspenseQuery`, `ensureQueryData` (React Router loaders), and `invalidateQueries` share one compile-time contract:

```typescript
// src/features/billing/api/billingQueries.ts
import { queryOptions } from '@tanstack/react-query';
import { apiClient } from '../../../shared/api/apiClient';
import { parseInvoiceDetail, parseInvoiceList, type InvoiceListParams } from './billingSchemas';

export const billingKeys = {
  all: ['billing'] as const,
  invoices: () => [...billingKeys.all, 'invoices'] as const,
  invoiceList: (filters: InvoiceListParams) => [...billingKeys.invoices(), 'list', filters] as const,
  invoiceDetails: () => [...billingKeys.invoices(), 'detail'] as const,
  invoiceDetail: (invoiceId: string) => [...billingKeys.invoiceDetails(), invoiceId] as const,
};

export function invoiceListQueryOptions(filters: InvoiceListParams) {
  return queryOptions({
    queryKey: billingKeys.invoiceList(filters),
    queryFn: async ({ signal }) => {
      const { data, error } = await apiClient.GET('/v1/invoices', {
        params: { query: filters },
        signal, // Mandatory AbortSignal forwarding
      });
      if (error) throw error;
      return parseInvoiceList(data);
    },
    staleTime: 30_000, // 30s fresh window
    gcTime: 5 * 60_000, // 5m inactive cache retention
  });
}

export function invoiceDetailQueryOptions(invoiceId: string) {
  return queryOptions({
    queryKey: billingKeys.invoiceDetail(invoiceId),
    queryFn: async ({ signal }) => {
      const { data, error } = await apiClient.GET('/v1/invoices/{invoiceId}', {
        params: { path: { invoiceId } },
        signal,
      });
      if (error) throw error;
      return parseInvoiceDetail(data);
    },
    staleTime: 60_000,
    gcTime: 10 * 60_000,
  });
}
```

### Why `AbortSignal` Propagation Is Non-Negotiable

When a user types into a search filter, switches tabs, or navigates away before a response returns, TanStack Query automatically aborts the `signal` passed to `queryFn`. Forwarding `signal` to `fetch` / `openapi-fetch`:
- Cancels in-flight browser requests immediately, saving bandwidth and backend compute.
- Prevents race conditions where slow stale responses overwrite newer state.
- Eliminates memory retention of orphaned response promises after unmount.

---

## 2. `QueryCache` & `MutationCache` Memory Governance

Unconfigured caches in long-lived SPAs (dashboards kept open for hours) quietly accumulate megabytes of stale queries and mutation entries.

### Production `QueryClient` Factory

```typescript
// src/shared/api/queryClient.ts
import { MutationCache, QueryCache, QueryClient } from '@tanstack/react-query';
import { isAuthExpiredError, normalizeApiError } from './apiErrors';

export function createAppQueryClient(onSessionExpired: () => void): QueryClient {
  return new QueryClient({
    queryCache: new QueryCache({
      onError: (error, query) => {
        const normalized = normalizeApiError(error);
        if (isAuthExpiredError(normalized)) {
          onSessionExpired();
          return;
        }
        // Only emit background-refetch telemetry when stale data is already displayed
        if (query.state.data !== undefined) {
          reportClientError(normalized, { scope: 'query-background-error' });
        }
      },
    }),
    mutationCache: new MutationCache({
      onError: (error, _variables, _context, mutation) => {
        const normalized = normalizeApiError(error);
        if (isAuthExpiredError(normalized)) {
          onSessionExpired();
          return;
        }
        if (!mutation.meta?.['suppressGlobalError']) {
          reportClientError(normalized, { scope: 'mutation-error' });
        }
      },
    }),
    defaultOptions: {
      queries: {
        staleTime: 30_000,
        gcTime: 5 * 60_000,
        refetchOnWindowFocus: false,
        retry: (failureCount, error) => {
          const normalized = normalizeApiError(error);
          // Never retry deterministic 4xx client errors (400, 401, 403, 404, 409, 422)
          if (normalized.status >= 400 && normalized.status < 500) {
            return false;
          }
          return failureCount < 2;
        },
      },
      mutations: {
        // Bound MutationCache retention so completed mutations don't linger in memory
        gcTime: 60_000,
        retry: false,
      },
    },
  });
}
```

### Memory Hygiene Rules

1. **Bounded `MutationCache` (`gcTime`)**: By default, mutations retain their `variables` and `data` in `MutationCache` until garbage collected (`gcTime`, default 5 minutes). For mutations carrying heavy payloads (file uploads, base64 blobs, large CSVs), explicitly set `gcTime: 0` on that `useMutation` so `File`/`Blob` references are released immediately on settle.
2. **Prevent Infinite-List Unbounded Growth**: For `useInfiniteQuery` feeds, set `maxPages` (TanStack Query v5 bi-directional windowing) so long scroll sessions do not retain thousands of DOM + cache items in heap memory.
3. **Mandatory Session & Tenant Purge**: On logout, session expiration, or multi-tenant workspace switch, always cancel active requests and wipe both caches so Tenant A's data can never flash or leak into Tenant B:
   ```typescript
   export async function purgeClientCachesOnAuthChange(client: QueryClient): Promise<void> {
     await client.cancelQueries();
     client.getMutationCache().clear();
     client.clear(); // Clears QueryCache completely
   }
   ```
4. **Never Store PII-Heavy Responses Forever**: For sensitive endpoints (e.g., personal tax records or one-time secrets), set `gcTime: 0` and `staleTime: 0` so data is evicted the instant the viewing component unmounts.

---

## 3. Mutations, Targeted Invalidation & Optimistic Rollback

- Prefer **scoped invalidation** (`queryClient.invalidateQueries({ queryKey: billingKeys.invoices() })`) over nuclear `invalidateQueries()` without a key prefix.
- When implementing optimistic updates (`onMutate`), always:
  1. Call `await queryClient.cancelQueries({ queryKey })` to stop competing refetches.
  2. Snapshot previous state (`const previous = queryClient.getQueryData(queryKey)`).
  3. Apply the immutable update via `queryClient.setQueryData(...)`.
  4. Roll back in `onError` using the snapshot and reconcile in `onSettled` via `invalidateQueries`.
- Pair `useSuspenseQuery` with `<Suspense fallback={...}>` and `<QueryErrorResetBoundary>` + `<ErrorBoundary>` for clean loading/error composition without repetitive `if (isPending)` checks inside nested widgets.
