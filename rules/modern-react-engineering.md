---
description: >-
  Automatically enforces production-strict modern React (v19+) and TypeScript (v5.9+) SPA engineering
  standards: strict TypeScript with noUncheckedIndexedAccess, erasableSyntaxOnly, discriminated unions,
  and BigInt monetary precision; clean React 19 functional architecture, Smart vs. Presentational split,
  component size budgets, Error Boundaries, and anti-useEffect-abuse discipline; React Router v7 SPA
  routing (per-route lazy, errorElement, composed guards); TanStack Query v5, openapi-typescript, and
  Zod v4 contract-first validation; Tailwind CSS v4 CSS-first theming and WCAG 2.2 AA accessibility;
  Vite 8+ Rolldown bundling, S3/CloudFront CSP readiness, and client secrets/PII hygiene; Vitest v5,
  React Testing Library, Playwright E2E, ESLint v10 flat config, and Prettier quality gates.
trigger: model_decision
---

# Modern React Engineering Guardrails & Skill Router

When designing, implementing, refactoring, auditing, or testing React SPAs and component libraries, strictly enforce the **Modern React 19+ & TypeScript 5.9+ Production-Strict Baseline** and activate the corresponding specialized skill:

| When working on... | Consult & Activate Skill | Key Focus Areas |
| :--- | :--- | :--- |
| **TypeScript 5.9+, Components, Hooks & Architecture** | `modern-react-typescript-and-architecture` | `strict` + `noUncheckedIndexedAccess` + `erasableSyntaxOnly`, discriminated unions, zero `any`/unsafe casts, ESM, `BigInt` monetary precision, React 19 functional components (`ref` as prop, `use()`, `useActionState`, `useEffectEvent`, React Compiler purity), Smart vs. Presentational split, component size budgets, Error Boundaries, and anti-`useEffect`-abuse discipline. |
| **Routing, Guards & URL State** | `modern-react-routing-and-navigation` | React Router v7 SPA Data Mode (`createBrowserRouter`), per-route `lazy` code-splitting, route-level `errorElement` isolation, composed auth/RBAC/feature-flag route guards, Zod-validated URL params/search params, and route-change focus management. |
| **Data Fetching, API Contracts & Validation** | `modern-react-data-and-contracts` | TanStack Query v5 (`queryKey` factories, `queryOptions`, mandatory `AbortSignal` propagation, `QueryCache`/`MutationCache` memory hygiene & logout/tenant purge), `openapi-typescript` + `openapi-fetch` contract-first layer, Zod v4 top-level formats & `z.treeifyError`/`z.flattenError` boundary/env validation, and state taxonomy. |
| **Styling & Accessibility** | `modern-react-styling-and-a11y` | Tailwind CSS v4 (`@tailwindcss/vite`, `@import "tailwindcss"`, `@theme` CSS-first tokens, native `@container` queries, zero legacy `tailwind.config.js`) and WCAG 2.2 AA (semantic HTML, Focus Not Obscured, 24×24px targets, async focus management, accessible focus traps, `aria-live` regions). |
| **Build, Performance & SPA Security** | `modern-react-vite-and-spa-security` | Vite 8+ Rolldown (`build.rolldownOptions.output.codeSplitting.groups`), bundle budgets, self-hosted WOFF2/variable fonts, Core Web Vitals, `vite:preloadError` recovery, S3/CloudFront CSP & Cache-Control readiness, zero secrets in `VITE_*`, and client-side PII hygiene. |
| **Testing, Linting & CI Quality Gates** | `modern-react-testing-and-quality` | Vitest v5 (`clearMocks: true`, `.vitest/` output, `@vitest/coverage-v8` relative globs & `coverage.ignoreNode`), React Testing Library + `userEvent.setup()` + MSW v2, Playwright E2E + `@axe-core/playwright`, ESLint v10 flat config (`defineConfig`, `typescript-eslint`, `react-hooks`, `jsx-a11y`), and Prettier. |

---

## Non-Negotiable Guardrails (Absolute Invariants)

1. **TypeScript 5.9+ Strictness, Modern ESM & `BigInt` Precision**:
   - Enforce `"strict": true`, `"noUncheckedIndexedAccess": true`, `"exactOptionalPropertyTypes": true`, `"verbatimModuleSyntax": true`, `"erasableSyntaxOnly": true`, and `"type": "module"` ESM.
   - Strictly prohibit `any`, `@ts-ignore`, and unsafe type assertions (`as Foo` without runtime narrowing). Model multi-state logic with discriminated unions and exhaustive `never` checks; replace TypeScript `enum` with `as const` objects + union types.
   - Never use IEEE-754 `number` for currency or high-precision ledger math. Represent monetary amounts as integer minor-unit `BigInt` values, serialize them as strings over JSON boundaries, and format via `Intl.NumberFormat` without lossy `Number()` conversion.

2. **Clean React 19+ Components, Size Budgets & Error Boundaries**:
   - Author pure functional components only. Use `ref` as a standard prop (never `forwardRef`), render `<Context>` directly, and uphold React Compiler purity (zero render-time mutations of props, state, or external variables).
   - Separate **Smart (Container/Route)** components (data orchestration, route wiring, mutations) from **Presentational (Pure UI)** components (props-in, callbacks-out, layout-agnostic).
   - Enforce a component size budget: target `<= 150` lines (soft limit) and split immediately past `250` lines or 3 levels of conditional JSX nesting into focused subcomponents or custom hooks.
   - Wrap application root, route branches, and failure-prone feature panels in Error Boundaries with recovery actions (`QueryErrorResetBoundary` where backed by TanStack Query).

3. **Zero Abusive `useEffect`**:
   - Never use `useEffect` to compute derived state, transform props into state, or react to user interactions. Derive values during render, reset local state via `key`, execute action logic inside event handlers/Actions, and use `useEffectEvent` for non-reactive callbacks inside genuine effects.
   - Reserve `useEffect` strictly for external system synchronization (DOM APIs, WebSockets, observers, third-party widgets) and always return a cleanup function (`AbortController`, `removeEventListener`, `unsubscribe`).

4. **React Router v7 Modular SPA Routing**:
   - Split every non-critical route via per-route `lazy` loading so route bundles download on demand.
   - Attach granular `errorElement` / `ErrorBoundary` handlers so route failures never blank the entire shell.
   - Compose authentication, authorization (RBAC), and feature-flag rules as reusable guard wrappers/layout routes, validating `returnTo` redirects against open-redirect vulnerabilities.

5. **Contract-First Data Layer & Bounded Query/Mutation Caches**:
   - Generate API types from OpenAPI specs via `openapi-typescript`; never maintain drifting hand-written API DTOs. Validate untrusted runtime boundaries (API responses where warranted, forms, URL search params, and `import.meta.env`) with **Zod v4** (`z.email()`, `z.uuid()`, `z.treeifyError()`, `z.flattenError()`).
   - Centralize TanStack Query v5 keys in hierarchical `queryKey` factories + `queryOptions()`. Always forward `queryFn`'s `signal` (`AbortSignal`) to HTTP calls.
   - Actively govern `QueryCache` and `MutationCache` memory (`gcTime`, `staleTime`, never caching raw `File`/`Blob` objects in mutation state) and invoke `queryClient.clear()` on logout or tenant switch.

6. **Tailwind CSS v4 CSS-First Architecture**:
   - Configure Tailwind CSS v4 with `@tailwindcss/vite`, `@import "tailwindcss";`, and `@theme` CSS design tokens — never scaffold legacy `tailwind.config.js`.
   - Use native `@container` queries for reusable component responsiveness and deterministic variant lookup maps (never dynamic interpolated class strings that defeat static scanning).

7. **WCAG 2.2 AA Accessibility by Construction**:
   - Use semantic HTML (`<main>`, `<nav>`, `<button>`, `<a>`, `<dialog>`, `<label>`/`aria-describedby`/`aria-invalid`) before reaching for ARIA roles.
   - Uphold WCAG 2.2 AA criteria: visible unobscured `:focus-visible` outlines (`scroll-margin-top` for sticky headers), minimum `24×24px` interactive targets, keyboard alternatives to dragging, and paste-friendly authentication forms.
   - Explicitly manage asynchronous focus (route changes, async panels, deleted list items), trap focus inside modals/drawers with `Escape` dismissal and focus restoration, and announce dynamic status/errors through persistently mounted `aria-live` regions.

8. **Vite 8+ Rolldown Bundles & Self-Hosted Assets**:
   - Configure code splitting via `build.rolldownOptions.output.codeSplitting.groups` (never deprecated `rollupOptions` or object `manualChunks`) and enforce compressed bundle budgets in CI.
   - Self-host all web fonts (WOFF2 / `@fontsource-variable/*`) with `font-display: swap` and preloading; never depend on external third-party font CDNs.
   - Register a `vite:preloadError` listener to recover gracefully from stale chunk hashes after atomic S3/CloudFront deployments.

9. **S3/CloudFront CSP Readiness & Zero-Trust Client Hygiene**:
   - Keep `index.html` and components free of inline `<script>` tags and inline event handlers so CloudFront can enforce strict `script-src 'self'`, `object-src 'none'`, and `frame-ancestors 'none'` without `'unsafe-inline'`.
   - Treat every `VITE_*` variable as public: zero secrets, private keys, or credentials in frontend env files. Never store PII or long-lived bearer tokens in `localStorage`, URL query strings, console output, or unsanitized telemetry payloads.

10. **Deterministic Vitest v5, Playwright & ESLint v10 Quality Gates**:
    - Standardize on **Vitest v5** + **React Testing Library** (accessible queries) + **`@testing-library/user-event`** (`userEvent.setup()`) + **MSW v2** + **`@vitest/coverage-v8`** (relative globs, `.vitest/` output, `coverage.ignoreNode` for React Compiler branches).
    - Verify critical journeys and WCAG 2.2 AA compliance via **Playwright** + `@axe-core/playwright` against production preview builds using role-based locators and zero hard sleeps.
    - Enforce **ESLint v10** flat config (`defineConfig` from `eslint/config`, `typescript-eslint`, `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y`) and **Prettier** as mandatory CI gates.

Consult the corresponding specialized skill before writing complex implementations, migrations, or architectural audits.
