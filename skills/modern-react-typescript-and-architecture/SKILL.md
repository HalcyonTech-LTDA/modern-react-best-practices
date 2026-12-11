---
name: modern-react-typescript-and-architecture
description: >-
  Use this skill when authoring, structuring, or refactoring TypeScript 5.9+ and React 19+ SPA codebases:
  strict compiler flags (strict, noUncheckedIndexedAccess, exactOptionalPropertyTypes, erasableSyntaxOnly),
  discriminated unions, zero any/unsafe casts, modern ESM and import defer, BigInt monetary/precision math,
  clean React 19 functional components, Smart vs. Presentational separation, component size budgets,
  Error Boundaries, React Compiler purity, and disciplined hooks without abusive useEffect.
---

# Modern TypeScript 5.9+ & React 19+ Architecture

This skill establishes strict type-safety, precision arithmetic, clean React 19+ component design, Error Boundary resilience, and disciplined hook usage without `useEffect` abuse.

## Key Capabilities & Reference Guides

1. **TypeScript 5.9+ Strictness, Modern ESM & `BigInt` Monetary Precision**:
   - Configure production-strict `tsconfig.json` (`strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `erasableSyntaxOnly`, `moduleResolution: "bundler"`).
   - Model state and domain logic with discriminated unions, exhaustive `never` guards, `satisfies`, and `as const` objects (replacing TypeScript `enum`).
   - Eliminate `any` and unsafe `as` casts via `unknown` narrowing and type predicates; leverage modern ESM (`"type": "module"`) and `import defer`.
   - Perform exact monetary and financial math with branded `BigInt` minor units, string wire serialization, and overflow-safe `Intl.NumberFormat` formatting.
   - See full guide: [TypeScript 5.9+ & Precision Modeling Guide](./references/typescript_59_and_precision.md).

2. **React 19+ Architecture, Size Budgets, Error Boundaries & Hook Discipline**:
   - Organize applications in feature-first vertical slices (`src/app/`, `src/features/<domain>/`, `src/shared/`).
   - Separate **Smart (Container/Route)** components from **Presentational (Pure UI)** components and enforce strict component size/complexity budgets (soft `<= 150` LOC, hard `<= 250` LOC).
   - Use React 19+ APIs (`ref` as a regular prop, `<Context>` directly, `use()`, `useActionState`, `useOptimistic`, `useEffectEvent`, `<Activity>`) while preserving React Compiler purity.
   - Replace abusive `useEffect` chains with render-time derivation, `key`-based resets, and event handlers; protect trees with hierarchical Error Boundaries.
   - See full guide: [React 19+ Architecture, Error Boundaries & Hook Discipline Guide](./references/react_19_architecture_and_hooks.md).

## Refactoring Workflow (Legacy React/TS -> Production-Strict Baseline)

1. **Harden Compiler Flags**: Enable `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, and `erasableSyntaxOnly`; eliminate `any`, `enum`, and unsafe `as` assertions.
2. **Isolate Domain Math**: Move currency and precision calculations into pure `BigInt` minor-unit domain modules with deterministic allocation and string serialization at I/O boundaries.
3. **Split Oversized Components**: Extract data fetching/routing into Smart containers and keep Presentational components pure, typed, and under the size budget.
4. **Audit Every `useEffect`**: Remove effects that derive state, mirror props, or respond to user events; add `AbortController`/cleanup to every remaining external synchronization effect.
5. **Upgrade React 19 Primitives & Boundaries**: Remove `forwardRef` and `.Provider` boilerplate, verify React Compiler purity, and wrap route/feature subtrees in Error Boundaries with recovery triggers.

## Quick Verification Checklist

- [ ] Are `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, and `erasableSyntaxOnly` enabled in `tsconfig.json`?
- [ ] Are there zero `any` types, zero `@ts-ignore` suppressions, zero `enum` declarations, and zero unnarrowed `as` casts?
- [ ] Are monetary/ledger calculations performed exclusively with `BigInt` minor units and serialized as strings over JSON?
- [ ] Is every component functional, React Compiler pure, clearly Smart or Presentational, and within the `<= 150` LOC target (`<= 250` LOC hard cap)?
- [ ] Are `forwardRef` and `<Context.Provider>` replaced with direct `ref` props and `<Context>`?
- [ ] Are zero `useEffect` calls used for derived state, prop syncing, or user-triggered mutations?
- [ ] Do application root, route branches, and critical feature panels have Error Boundaries with actionable recovery?
