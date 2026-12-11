---
name: modern-react-testing-and-quality
description: >-
  Use this skill when setting up, writing, or auditing automated tests, linting, formatting, and CI
  quality gates for modern React 19+ / TypeScript 5.9+ SPAs: Vitest v5, React Testing Library,
  @testing-library/user-event, @vitest/coverage-v8 (relative globs, .vitest output, ignoreNode),
  MSW v2 network boundary fakes, Playwright E2E with @axe-core/playwright WCAG 2.2 AA gates,
  ESLint v10 flat config (defineConfig, typescript-eslint, react-hooks, jsx-a11y), and Prettier.
---

# Modern React Testing, Linting & CI Quality Gates

This skill guides deterministic testing and static quality enforcement using **Vitest v5**, **React Testing Library**, **`@testing-library/user-event`**, **`@vitest/coverage-v8`**, **MSW v2**, **Playwright E2E**, **ESLint v10 flat config**, and **Prettier**.

## Key Capabilities & Reference Guides

1. **Vitest v5, React Testing Library, MSW v2 & Playwright E2E**:
   - Configure **Vitest v5** (Node `>= 22.12.0`, `clearMocks: true` default, strict top-level `vi.mock()`, unified `.vitest/` output directory) with **`@vitest/coverage-v8`** relative `include`/`exclude` globs, thresholds, and `coverage.ignoreNode` (Vitest 5.1+) for React Compiler cache branches.
   - Write behavior-driven component tests with **React Testing Library** accessible queries (`getByRole`, `getByLabelText`) and **`userEvent.setup()`** per test — zero implementation-detail assertions.
   - Intercept HTTP boundaries deterministically with **MSW v2** (`http.get`, `HttpResponse.json`) instead of mocking `fetch` or TanStack Query hooks directly; test routes via `createMemoryRouter`.
   - Author resilient **Playwright E2E** journeys against `vite preview` production builds using role locators, web-first assertions (zero `waitForTimeout`), failure traces, and **`@axe-core/playwright`** WCAG 2.2 AA gates.
   - See full guide: [Vitest v5, RTL, MSW v2 & Playwright E2E Guide](./references/vitest_5_rtl_and_playwright.md).

2. **ESLint v10 Flat Config, Prettier & CI Quality Gates**:
   - Configure **ESLint v10** native flat config (`eslint.config.js`) using `// @ts-check`, `defineConfig` from `eslint/config`, `@eslint/js`, `typescript-eslint` (`strictTypeChecked` with `projectService: true`), `eslint-plugin-react-hooks` (`configs.flat.recommended` including React Compiler checks), `eslint-plugin-jsx-a11y`, `eslint-plugin-react-refresh`, architectural boundary rules, and `eslint-config-prettier`.
   - Enforce deterministic **Prettier** formatting (with Tailwind v4 class sorting) and an ordered fail-fast CI quality gate pipeline.
   - See full guide: [ESLint v10, Prettier & CI Quality Gates Guide](./references/eslint_10_prettier_and_ci_gates.md).

## Testing Pyramid Strategy

1. **Pure Domain Unit Tests (Vitest — Node environment, zero DOM)**: Pure TypeScript logic, `BigInt` monetary calculations, Zod v4 schemas, `sanitizeReturnTo`, and formatters.
2. **Component & Integration Tests (Vitest + RTL + `userEvent` + MSW v2)**: Smart/Presentational components, forms, Error Boundaries, React Router v7 routes (`createMemoryRouter`), and TanStack Query v5 lifecycles tested via accessible queries and real HTTP boundary interception.
3. **End-to-End & A11y Journeys (Playwright + `@axe-core/playwright`)**: Critical user flows executed in real browsers against the built Vite 8 production preview with strict CSP headers enabled.

## Quick Verification Checklist

- [ ] Is Vitest v5 configured with `@vitest/coverage-v8`, relative `coverage.include`/`exclude` globs, `.vitest/` ignored in `.gitignore`, and enforced coverage thresholds?
- [ ] Do all component tests use `userEvent.setup()` and accessible RTL queries (`getByRole`, `getByLabelText`), avoiding internal state/CSS class assertions?
- [ ] Are HTTP boundaries mocked via MSW v2 with `server.resetHandlers()` in `afterEach` and a fresh `QueryClient` (`retry: false`) per test?
- [ ] Do Playwright E2E specs run against the production preview build, use role-based locators with zero `waitForTimeout`, and assert zero WCAG 2.2 AA violations via `@axe-core/playwright`?
- [ ] Does `eslint.config.js` use ESLint v10 `defineConfig` flat config with `typescript-eslint` strict type-checked rules, `eslint-plugin-react-hooks` flat config, `eslint-plugin-jsx-a11y`, and `eslint-config-prettier`?
- [ ] Does CI enforce `tsc --noEmit`, ESLint, Prettier, OpenAPI drift, Vitest coverage, Vite build + bundle budgets, and Playwright E2E?
