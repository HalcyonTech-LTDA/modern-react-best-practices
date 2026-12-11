---
name: modern-react-data-and-contracts
description: >-
  Use this skill when building, refactoring, or auditing React SPA data fetching, API contracts,
  cache lifecycle, and runtime validation: TanStack Query v5 (queryKey factories, queryOptions,
  AbortSignal propagation, QueryCache/MutationCache memory hygiene, logout/tenant purge),
  openapi-typescript and openapi-fetch contract-first clients, Zod v4 (top-level string formats,
  z.treeifyError/z.flattenError, boundary and env validation), and server/URL/client state taxonomy.
---

# Modern React Data Layer, API Contracts & Validation

This skill governs contract-first API integration and server-state lifecycle management using **TanStack Query v5**, **`openapi-typescript`**, and **Zod v4**, preventing DTO drift, leaked requests, unbounded cache memory growth, and unvalidated external boundaries.

## Key Capabilities & Reference Guides

1. **TanStack Query v5, `queryKey` Factories, `AbortSignal` & Cache/Memory Hygiene**:
   - Structure deterministic hierarchical `queryKey` factories paired with `queryOptions()` / `infiniteQueryOptions()`.
   - Propagate `queryFn`'s `signal` (`AbortSignal`) to every HTTP request so unmounted/superseded queries cancel cleanly.
   - Govern `QueryCache` and `MutationCache` memory intentionally (`staleTime`, `gcTime`, preventing large `File`/`Blob` payload retention in `MutationCache`, mandatory `queryClient.clear()` on logout or tenant switch).
   - Coordinate optimistic updates with rollback, scoped invalidation, global RFC 7807 error handling, and `useSuspenseQuery` + `QueryErrorResetBoundary`.
   - See full guide: [TanStack Query v5 & Cache Lifecycle Guide](./references/tanstack_query_v5_and_cache.md).

2. **Contract-First `openapi-typescript` & Zod v4 Boundary Validation**:
   - Generate TypeScript API contracts from OpenAPI 3.1 specs using `openapi-typescript` + `openapi-fetch` and enforce zero-drift in CI.
   - Apply **Zod v4** idioms: tree-shakeable top-level string formats (`z.email()`, `z.uuid()`, `z.url()`), standalone error formatters (`z.treeifyError()`, `z.flattenError()`, `z.prettifyError()`), `BigInt` decimal-string parsing, form validation, and fail-fast `import.meta.env` validation.
   - Enforce a clear **State Taxonomy** separating Server State, URL State, Local UI State, and minimal global client state.
   - See full guide: [OpenAPI Contract-First & Zod v4 Validation Guide](./references/openapi_and_zod_v4_contracts.md).

## State Taxonomy Decision Matrix

| State Category | Source of Truth | Never Use |
| :--- | :--- | :--- |
| **Server / Remote State** | TanStack Query v5 (`useQuery`, `useSuspenseQuery`, `useMutation`) | `useEffect` + `useState`, Redux/Zustand mirror caches |
| **Navigation / Shareable View State** | React Router v7 URL params & `useSearchParams` + Zod v4 | Duplicated local state synced via `useEffect` |
| **Local Ephemeral UI State** | `useState`, `useReducer`, React 19 `useActionState` | Global Context or global stores |
| **Cross-Cutting App Shell State** | Narrow React Context (theme, auth session identity) or lightweight atomic store | Monolithic root Context causing full-tree re-renders |

## Quick Verification Checklist

- [ ] Are all API types generated from OpenAPI via `openapi-typescript` (zero drifting hand-written DTOs)?
- [ ] Does every TanStack Query hook use a typed `queryKey` factory + `queryOptions()`?
- [ ] Does every `queryFn` forward `{ signal }` (`AbortSignal`) into the underlying HTTP client?
- [ ] Are `staleTime` and `gcTime` tuned intentionally, and does logout/tenant switch call `queryClient.cancelQueries()` + `queryClient.clear()`?
- [ ] Does `MutationCache` avoid retaining large binary payloads (`File`/`Blob`) indefinitely?
- [ ] Does every runtime boundary (forms, URL search params, untrusted API responses, `import.meta.env`) validate via **Zod v4** using top-level formats (`z.email()`, `z.uuid()`) and standalone `z.treeifyError()` / `z.flattenError()`?
