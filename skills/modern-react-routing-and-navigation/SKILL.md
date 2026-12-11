---
name: modern-react-routing-and-navigation
description: >-
  Use this skill when designing, implementing, or auditing SPA routing and navigation with React Router v7:
  createBrowserRouter Data Mode architecture, per-route lazy code-splitting, granular errorElement and
  ErrorBoundary isolation, composed auth/RBAC/feature-flag route guards, Zod-validated URL params and
  search params, open-redirect defense, View Transitions, and accessible route-change focus management.
---

# Modern React Router v7 SPA Routing & Navigation

This skill guides the implementation of modular, code-split, resilient, and accessible SPA routing with **React Router v7** in Data Mode (`createBrowserRouter`), optimized for static Vite 8+ deployments (e.g., AWS S3 + CloudFront).

## Key Capabilities & Reference Guides

1. **React Router v7 SPA Data Mode, Per-Route `lazy` & `errorElement`**:
   - Structure route trees with `createBrowserRouter` and `<RouterProvider />` (and distinguish clearly from SSR Framework Mode).
   - Split every feature route via per-route `lazy` imports so components, loaders, and route error boundaries download strictly on demand.
   - Attach granular `errorElement` / `ErrorBoundary` handlers using `isRouteErrorResponse()` to differentiate 401/403/404 responses from runtime faults.
   - Manage navigation pending states (`useNavigation()`), `<ScrollRestoration />`, and opt-in `viewTransition` links.
   - See full guide: [React Router v7 SPA Architecture Guide](./references/react_router_v7_spa.md).

2. **Composed Route Guards, Error Recovery & Zod-Validated URL State**:
   - Compose authentication, RBAC permission, and feature-flag checks cleanly via nested layout guard routes and composable loader guards (`composeGuards`).
   - Prevent open-redirect vulnerabilities when preserving `returnTo` URLs across login redirects.
   - Treat URL params and search params as a typed, bookmarkable state source validated with **Zod v4** schemas.
   - Manage `document.title` and keyboard focus restoration on every SPA navigation transition.
   - See full guide: [Composed Guards, Errors & URL State Guide](./references/guards_errors_and_url_state.md).

## Route Design Workflow

1. **Define Route Contract**: Centralize typed route path constants and param builders so links and redirects never drift into magic strings.
2. **Partition Route Chunks**: Keep the app shell lean and attach `lazy` loaders to every non-initial route module.
3. **Layer Guard Layouts**: Wrap protected subtrees in composed auth/RBAC layout routes with safe `returnTo` handling.
4. **Isolate Failure Domains**: Provide a root `errorElement` plus domain-level `errorElement`s so an isolated feature failure preserves global navigation.
5. **Validate URL State**: Parse `useParams()` and `useSearchParams()` through Zod v4 schemas with deterministic fallback values.
6. **Verify Accessibility**: Confirm every route updates `document.title`, moves focus to the page landmark/heading, and works with keyboard navigation.

## Quick Verification Checklist

- [ ] Is `react-router` (v7 single package, not legacy `react-router-dom` v5/v6 patterns) used with `createBrowserRouter`?
- [ ] Does every non-critical feature route use per-route `lazy` code-splitting?
- [ ] Do both the root layout and feature subtrees define explicit `errorElement` / `ErrorBoundary` recovery UI?
- [ ] Are auth, RBAC, and feature-flag rules composed as reusable guard routes/loaders without duplicating redirect logic?
- [ ] Are `returnTo` query parameters strictly validated to same-origin relative paths (preventing open redirects)?
- [ ] Are `useParams()` and `useSearchParams()` validated via Zod v4 schemas?
- [ ] Does route navigation reset focus and update `document.title` cleanly for screen reader users?
