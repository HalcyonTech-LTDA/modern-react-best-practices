<div align="center">

<a href="https://www.halcyontech.com.br/" target="_blank" rel="noopener noreferrer">
  <img src="assets/halcyon-horizontal-cor.svg" alt="Halcyon Tech" height="60">
</a>

# Modern React Best Practices Plugin
### Production-Strict React 19+, TypeScript 5.9+, Vite 8+ & Enterprise SPA Architecture

[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin%20v1.0.0-4F46E5.svg)](https://antigravity.google)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981.svg)](./LICENSE)
[![Website](https://img.shields.io/badge/Website-halcyontech.com.br-008080.svg)](https://www.halcyontech.com.br/)
[![Organization](https://img.shields.io/badge/Organization-HalcyonTech--LTDA-black.svg)](https://github.com/HalcyonTech-LTDA)

<p align="center">
  <b>Production-strict modern React 19+ and TypeScript 5.9+ SPA best practices covering clean component architecture, React Router v7, TanStack Query v5, openapi-typescript, Zod v4, Tailwind CSS v4, WCAG 2.2 AA accessibility, Vite 8+ Rolldown builds, S3/CloudFront CSP & PII hygiene, Vitest v5, Playwright E2E, ESLint v10 flat config, and Prettier.</b>
</p>

</div>

---

## Installation & Verification

### Antigravity CLI (`agy`)

Install directly into your Antigravity environment via the CLI:

```bash
agy plugin install https://github.com/HalcyonTech-LTDA/modern-react-best-practices
```

Verify that the plugin is active and conforms to the strict official schema:

```bash
agy plugin list
agy plugin validate --strict ./modern-react-best-practices
```

---

## Overview & Strategic Mission

Modern React SPAs sit on a rapidly evolved foundation: **React 19+**, **TypeScript 5.9+**, **React Router v7**, **TanStack Query v5**, **Zod v4**, **Tailwind CSS v4**, **Vite 8+ (Rolldown)**, **Vitest v5**, and **ESLint v10**. Without explicit engineering guardrails, AI-assisted and fast-moving teams routinely drift into fragile anti-patterns:

- **Type Erasion & Financial Precision Bugs**: Allowing `any`, unsafe `as` assertions, unchecked index access, runtime `enum` declarations, and IEEE-754 floating-point math for monetary values instead of strict TypeScript 5.9+ and branded `BigInt` minor units.
- **Bloated Components & `useEffect` Abuse**: Writing 600-line mixed data/UI components, `forwardRef` boilerplate, and cascading `useEffect` chains for derived state or user actions instead of clean Smart vs. Presentational separation, Error Boundaries, and render-time derivation.
- **Monolithic Routing & Unbounded Caches**: Shipping single-bundle routes without `lazy` splitting or `errorElement`, forgetting `AbortSignal` cancellation in TanStack Query, retaining unbounded `MutationCache` payloads, and skipping cache purge on logout/tenant change.
- **Drifting DTOs & Unvalidated Boundaries**: Maintaining hand-written API types instead of `openapi-typescript` contracts and skipping Zod v4 runtime validation on API responses, forms, URL search params, and `import.meta.env`.
- **Legacy Styling & Accessibility Regressions**: Generating deprecated `tailwind.config.js`, viewport-coupled widgets, `div` click handlers, obscured focus rings, broken modal focus traps, and silent async state updates that fail WCAG 2.2 AA.
- **Insecure Static SPA Builds & Brittle Tests**: Using deprecated Rollup `manualChunks`, external font CDNs that break strict S3/CloudFront CSP, leaking secrets/PII into `VITE_*` or `localStorage`, and mocking `useQuery` instead of deterministic Vitest v5 + RTL + MSW v2 + Playwright E2E + ESLint v10 gates.

This plugin establishes a **Production-Strict Modern React SPA Baseline** across **six cohesive pillars**:

```mermaid
flowchart TD
    Core["Modern React 19+ & TypeScript 5.9+ SPA System"]
    P1["1. TypeScript 5.9+ & Architecture\nstrict, BigInt, React 19, Error Boundaries"]
    P2["2. React Router v7 SPA\nPer-Route lazy, errorElement, Guards"]
    P3["3. Data & Contracts\nTanStack Query v5, openapi-ts, Zod v4"]
    P4["4. Styling & A11y\nTailwind v4 CSS-First, WCAG 2.2 AA"]
    P5["5. Vite 8+ & SPA Security\nRolldown, Budgets, S3/CloudFront CSP"]
    P6["6. Testing & Quality Gates\nVitest v5, RTL, Playwright, ESLint v10"]

    Core --> P1
    Core --> P2
    Core --> P3
    Core --> P4
    Core --> P5
    Core --> P6
```

---

## Specialized Skills Index

This plugin provides **six specialized skills** loaded progressively on demand, backed by **12 focused reference guides**:

| Skill | Focus Area | Key Capabilities |
| :--- | :--- | :--- |
| [`modern-react-typescript-and-architecture`](skills/modern-react-typescript-and-architecture/SKILL.md) | TypeScript 5.9+ & React 19+ UI | `strict`, `noUncheckedIndexedAccess`, `erasableSyntaxOnly`, discriminated unions, zero `any`/casts, modern ESM, `BigInt` monetary precision, Smart vs. Presentational split, size budgets, Error Boundaries, React Compiler purity, and anti-`useEffect`-abuse discipline. |
| [`modern-react-routing-and-navigation`](skills/modern-react-routing-and-navigation/SKILL.md) | React Router v7 SPA Routing | `createBrowserRouter` Data Mode, per-route `lazy` code-splitting, granular `errorElement` isolation, composed auth/RBAC/feature-flag guards, open-redirect-safe `returnTo`, Zod-validated URL state, and route-change focus management. |
| [`modern-react-data-and-contracts`](skills/modern-react-data-and-contracts/SKILL.md) | TanStack Query v5, OpenAPI & Zod v4 | `queryKey` factories, `queryOptions()`, mandatory `AbortSignal` forwarding, `QueryCache`/`MutationCache` memory hygiene & logout/tenant purge, `openapi-typescript` + `openapi-fetch`, Zod v4 top-level formats & `z.treeifyError`/`z.flattenError`, and `import.meta.env` validation. |
| [`modern-react-styling-and-a11y`](skills/modern-react-styling-and-a11y/SKILL.md) | Tailwind CSS v4 & WCAG 2.2 AA | `@tailwindcss/vite`, CSS-first `@import "tailwindcss"` & `@theme` tokens, native `@container` queries, semantic HTML, WCAG 2.2 AA (Focus Not Obscured, 24×24px targets, Accessible Auth), async focus management, focus traps with restoration, and `aria-live` regions. |
| [`modern-react-vite-and-spa-security`](skills/modern-react-vite-and-spa-security/SKILL.md) | Vite 8+ Rolldown & SPA Security | `build.rolldownOptions.output.codeSplitting.groups`, compressed bundle budgets, self-hosted WOFF2/variable fonts, `vite:preloadError` stale-chunk recovery, S3/CloudFront CSP & Cache-Control readiness, zero secrets in `VITE_*`, and client-side PII hygiene. |
| [`modern-react-testing-and-quality`](skills/modern-react-testing-and-quality/SKILL.md) | Testing, Linting & CI Gates | Vitest v5 (`clearMocks: true`, `.vitest/` output, `@vitest/coverage-v8` relative globs & `ignoreNode`), React Testing Library + `userEvent.setup()` + MSW v2, Playwright E2E + `@axe-core/playwright`, ESLint v10 flat config (`defineConfig`, `typescript-eslint`, `react-hooks`, `jsx-a11y`), and Prettier. |

---

## Non-Negotiable Guardrails (Absolute Invariants)

1. **TypeScript 5.9+ Strictness & `BigInt` Precision**: Enforce `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `erasableSyntaxOnly`, discriminated unions, zero `any`/unsafe casts, modern ESM, and `BigInt` minor units for currency/precision math.
2. **Clean React 19+ Components & Size Budgets**: Functional components only, `ref` as prop (zero `forwardRef`), Smart vs. Presentational split, `<= 150` LOC target (`<= 250` LOC hard cap), React Compiler purity, and hierarchical Error Boundaries.
3. **Zero Abusive `useEffect`**: Never derive state, sync props, or fire user-action mutations in `useEffect`; reserve effects strictly for external system synchronization with mandatory cleanup.
4. **React Router v7 Modularity**: Per-route `lazy` chunks, granular `errorElement` boundaries, composed route guards, and Zod-validated URL state.
5. **Contract-First Data & Bounded Caches**: `openapi-typescript` DTOs + Zod v4 runtime boundary validation + TanStack Query v5 `queryKey` factories, `AbortSignal` forwarding, bounded `MutationCache` retention, and `queryClient.clear()` on auth/tenant change.
6. **Tailwind CSS v4 CSS-First**: `@tailwindcss/vite` + `@theme` tokens + native `@container` queries with zero legacy `tailwind.config.js`.
7. **WCAG 2.2 AA by Construction**: Semantic HTML, unobscured `:focus-visible`, `>= 24×24px` targets, async focus management, focus traps with restoration, and mounted `aria-live` regions.
8. **Vite 8+ Rolldown & Self-Hosted Assets**: `build.rolldownOptions.output.codeSplitting.groups`, compressed bundle budgets, self-hosted WOFF2 fonts, and `vite:preloadError` recovery.
9. **S3/CloudFront CSP & Zero-Trust Client Hygiene**: Zero inline scripts (`script-src 'self'`), zero secrets in `VITE_*`, zero PII or long-lived tokens in `localStorage`/URLs/logs/telemetry.
10. **Deterministic Quality Gates**: Vitest v5 + RTL + `userEvent` + MSW v2 + `@vitest/coverage-v8`, Playwright E2E + `@axe-core/playwright`, ESLint v10 flat config + Prettier.

---

## Quick Start Example: Idiomatic React 19 + TS 5.9 + TanStack Query v5

```tsx
import { useQuery } from '@tanstack/react-query';
import { formatMoney, type Money } from '../domain/money';
import { invoiceDetailQueryOptions } from '../api/billingQueries';

interface InvoiceCardProps {
  readonly title: string;
  readonly total: Money;
  readonly onVoid: () => void;
}

// Presentational component: pure props-in, callbacks-out, @container responsive
function InvoiceCard({ title, total, onVoid }: InvoiceCardProps) {
  return (
    <article className="@container/card rounded-card border border-surface-200 bg-surface-0 p-4">
      <div className="flex flex-col gap-3 @sm/card:flex-row @sm/card:items-center @sm/card:justify-between">
        <div>
          <h2 className="text-base font-semibold text-ink-900">{title}</h2>
          <p className="font-mono text-lg font-medium text-ink-900">{formatMoney(total, 'en-US')}</p>
        </div>
        <button
          type="button"
          onClick={onVoid}
          className="min-h-10 rounded-md bg-danger-700 px-4 text-sm font-medium text-white"
        >
          Void invoice
        </button>
      </div>
    </article>
  );
}

// Smart container: orchestrates TanStack Query v5 + AbortSignal-backed queryOptions
export function InvoiceDetailSection({ invoiceId }: { readonly invoiceId: string }) {
  const { data, status } = useQuery(invoiceDetailQueryOptions(invoiceId));

  if (status === 'pending') {
    return (
      <div role="status" aria-live="polite" className="text-sm text-ink-600">
        Loading invoice...
      </div>
    );
  }
  if (status === 'error') {
    return (
      <p role="alert" className="text-sm text-danger-700">
        Unable to load invoice details.
      </p>
    );
  }

  return (
    <InvoiceCard
      title={`Invoice ${data.id.slice(0, 8)}`}
      total={data.total}
      onVoid={() => void 0}
    />
  );
}
```

---

## What's Included (Component Catalog)

### Contextual Rules (`rules/`)
- [`rules/modern-react-engineering.md`](rules/modern-react-engineering.md): Automatic guardrails, 6-skill router, and the 10 non-negotiable Modern React SPA invariants.

### Procedural Skills (`skills/`)
- [`skills/modern-react-typescript-and-architecture/SKILL.md`](skills/modern-react-typescript-and-architecture/SKILL.md) + 2 reference guides
- [`skills/modern-react-routing-and-navigation/SKILL.md`](skills/modern-react-routing-and-navigation/SKILL.md) + 2 reference guides
- [`skills/modern-react-data-and-contracts/SKILL.md`](skills/modern-react-data-and-contracts/SKILL.md) + 2 reference guides
- [`skills/modern-react-styling-and-a11y/SKILL.md`](skills/modern-react-styling-and-a11y/SKILL.md) + 2 reference guides
- [`skills/modern-react-vite-and-spa-security/SKILL.md`](skills/modern-react-vite-and-spa-security/SKILL.md) + 2 reference guides
- [`skills/modern-react-testing-and-quality/SKILL.md`](skills/modern-react-testing-and-quality/SKILL.md) + 2 reference guides

---

## Directory Hierarchy

```text
modern-react-best-practices/
├── plugin.json                                                      # Official Antigravity manifest (schema v1)
├── LICENSE                                                          # MIT License (Copyright 2026 HalcyonTech LTDA)
├── .gitignore                                                       # Ignores system junk, logs & installed_version.json
├── .gitattributes                                                   # Deterministic LF line endings (* text=auto eol=lf)
├── README.md                                                        # Golden Standard documentation & runbook
├── assets/
│   ├── logo.svg                                                     # Official Halcyon Tech marketplace icon
│   └── halcyon-horizontal-cor.svg                                   # Official Halcyon Tech horizontal brand card
├── rules/
│   └── modern-react-engineering.md                                  # Normative guardrails and 6-skill router
└── skills/
    ├── modern-react-typescript-and-architecture/
    │   ├── SKILL.md                                                 # TS 5.9+, BigInt, React 19 & Hook discipline workflow
    │   └── references/
    │       ├── typescript_59_and_precision.md                       # Strict tsconfig, ESM, unions & BigInt money math
    │       └── react_19_architecture_and_hooks.md                   # Smart vs UI, size budgets, Error Boundaries & hooks
    ├── modern-react-routing-and-navigation/
    │   ├── SKILL.md                                                 # React Router v7 SPA routing workflow
    │   └── references/
    │       ├── react_router_v7_spa.md                               # createBrowserRouter, lazy routes & errorElement
    │       └── guards_errors_and_url_state.md                       # Composed guards, safe returnTo & Zod URL state
    ├── modern-react-data-and-contracts/
    │   ├── SKILL.md                                                 # Contract-first data & cache workflow
    │   └── references/
    │       ├── tanstack_query_v5_and_cache.md                       # queryKey factories, AbortSignal & cache memory hygiene
    │       └── openapi_and_zod_v4_contracts.md                      # openapi-typescript, Zod v4 boundaries & env validation
    ├── modern-react-styling-and-a11y/
    │   ├── SKILL.md                                                 # Tailwind v4 & WCAG 2.2 AA workflow
    │   └── references/
    │       ├── tailwind_v4_css_first.md                             # @tailwindcss/vite, @theme tokens & @container queries
    │       └── wcag_22_aa_and_focus.md                              # Semantic HTML, WCAG 2.2 AA, focus traps & aria-live
    ├── modern-react-vite-and-spa-security/
    │   ├── SKILL.md                                                 # Vite 8+ Rolldown & S3/CloudFront security workflow
    │   └── references/
    │       ├── vite_8_rolldown_and_budgets.md                       # Rolldown codeSplitting, budgets, self-hosted fonts
    │       └── spa_csp_cloudfront_and_pii_hygiene.md                # S3/CloudFront CSP, Cache-Control & client PII hygiene
    └── modern-react-testing-and-quality/
        ├── SKILL.md                                                 # Vitest v5, Playwright & ESLint v10 workflow
        └── references/
            ├── vitest_5_rtl_and_playwright.md                       # Vitest v5, coverage-v8, RTL, MSW v2 & Playwright axe
            └── eslint_10_prettier_and_ci_gates.md                   # ESLint v10 flat config, Prettier & CI quality gates
```

---

## 💡 Prompt Recipes & Use Cases

Copy and paste these prompts directly into your Antigravity chat:

### 1. Strict TypeScript 5.9 & React 19 Modernization
> *"Refactor this billing feature to TypeScript 5.9 strict mode (`noUncheckedIndexedAccess`, `erasableSyntaxOnly`), replace floating-point prices with branded `BigInt` minor units, split Smart and Presentational components under the 150-line target, remove abusive `useEffect` hooks, and wrap it in a `QueryErrorResetBoundary`."*

### 2. Contract-First Data Layer & Composed Router Guards
> *"Design the `invoices` feature using `openapi-typescript` + `openapi-fetch`, Zod v4 runtime boundary validation (`z.uuid()`, `z.email()`, `z.flattenError()`), TanStack Query v5 `queryKey` factories with `AbortSignal` forwarding, and React Router v7 lazy routes behind composed auth/RBAC guards."*

### 3. Tailwind v4, WCAG 2.2 AA & S3/CloudFront Hardening Audit
> *"Audit this Vite 8 SPA for Tailwind v4 CSS-first `@theme`/`@container` compliance, WCAG 2.2 AA focus traps and `aria-live` announcements, Rolldown `codeSplitting.groups` budgets, self-hosted fonts, strict CloudFront `script-src 'self'` CSP readiness, and client-side secrets/PII leaks."*

### 4. Deterministic Vitest v5, Playwright & ESLint v10 Setup
> *"Configure Vitest v5 with `@vitest/coverage-v8`, React Testing Library + `userEvent.setup()` + MSW v2, Playwright E2E with `@axe-core/playwright` (`wcag22aa`), ESLint v10 flat config (`defineConfig`, `typescript-eslint`, `react-hooks`, `jsx-a11y`), and Prettier."*

---

## 📄 License & Corporate Governance

Distributed under the **MIT License**. See [LICENSE](LICENSE) for the full text.

Engineered with precision and excellence by **[Halcyon Tech](https://www.halcyontech.com.br/)** &mdash; [GitHub Organization](https://github.com/HalcyonTech-LTDA).
