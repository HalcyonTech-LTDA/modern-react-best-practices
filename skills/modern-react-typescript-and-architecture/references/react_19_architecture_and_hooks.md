# React 19+ Architecture, Error Boundaries & Hook Discipline

Modern React 19+ applications prioritize feature-first modularity, pure functional rendering compatible with the React Compiler, bounded component complexity, resilient Error Boundaries, and strict elimination of abusive `useEffect` chains.

---

## 1. Feature-First Vertical Slice Architecture

Group files by **business domain**, not by global technical layer (`/components`, `/hooks`, `/utils` dumping grounds):

```text
src/
├── app/                         # Bootstrap, router tree, providers, global error boundary
│   ├── App.tsx
│   ├── providers.tsx
│   └── router.tsx
├── features/                    # Self-contained vertical business slices
│   ├── billing/
│   │   ├── api/                 # Query keys, queryOptions, OpenAPI client calls, Zod parsers
│   │   ├── components/          # Smart + Presentational feature components
│   │   ├── domain/              # Pure TypeScript rules (BigInt money math, validators)
│   │   ├── hooks/               # Feature-specific custom hooks
│   │   ├── routes/              # Lazy route entry points & route ErrorBoundaries
│   │   └── index.ts             # Narrow public API (only what other features/app need)
│   └── auth/
└── shared/                      # Cross-cutting, domain-agnostic primitives only
    ├── api/                     # Configured openapi-fetch client & QueryClient factory
    ├── config/                  # Zod-validated env.ts
    ├── ui/                      # Design-system Presentational primitives (Button, Dialog, Field)
    └── lib/                     # Pure utilities (money formatting, cn, focus helpers)
```

**Dependency Rule**: `app` -> `features` -> `shared`. Features must never reach into another feature's internal subdirectories (`features/orders/components/...` from `features/billing`); enforce this via ESLint `no-restricted-imports`.

---

## 2. Smart vs. Presentational Separation & Component Size Budgets

### Smart (Container / Route) vs. Presentational (Pure UI)

| Dimension | Smart Component (`*Page`, `*Container`, `*Section`) | Presentational Component (`*Card`, `*Table`, `*FormView`) |
| :--- | :--- | :--- |
| **Responsibilities** | Reads TanStack Query / Router state, triggers mutations, coordinates navigation and error states | Renders semantic HTML + Tailwind CSS v4 from props and emits typed user intent callbacks |
| **Data Coupling** | Knows about `useQuery`, `useMutation`, `useParams`, `useSearchParams` | Zero direct `fetch`, `useQuery`, or router coupling (except `Link` when purely navigational) |
| **Testability** | Tested with MSW v2 + `QueryClientProvider` + `createMemoryRouter` | Tested instantaneously with plain props and `userEvent` |

### Component Size & Complexity Budgets

- **Soft Target**: `<= 150` lines per component file.
- **Hard Ceiling**: `<= 250` lines. Beyond this ceiling, refactor immediately by:
  1. Extracting cohesive visual sub-regions into Presentational child components.
  2. Extracting non-trivial state orchestration or browser-API synchronization into a focused custom hook (`use*`).
  3. Moving pure data transformations, sorting, and `BigInt` calculations into `domain/` pure functions.
- **JSX Nesting**: Avoid nested ternary chains (`a ? (b ? ... : ...) : ...`). Extract named helper components or early-return on discriminated union `status` tags.
- **Props Discipline**: Keep prop surfaces cohesive (prefer structured domain view-models over 12+ loose boolean flags).

---

## 3. React 19+ Idioms & React Compiler Readiness

### Modern React 19 APIs

1. **`ref` as a Regular Prop (Zero `forwardRef`)**:
   ```tsx
   import type { ComponentPropsWithRef } from 'react';

   type TextInputProps = ComponentPropsWithRef<'input'> & {
     readonly label: string;
     readonly errorMessage?: string;
   };

   export function TextInput({ id, label, errorMessage, ref, ...rest }: TextInputProps) {
     const errorId = errorMessage ? `${id}-error` : undefined;
     return (
       <div className="flex flex-col gap-1.5">
         <label htmlFor={id} className="text-sm font-medium text-ink-900">
           {label}
         </label>
         <input
           id={id}
           ref={ref}
           aria-invalid={errorMessage ? true : undefined}
           aria-describedby={errorId}
           {...rest}
         />
         {errorMessage ? (
           <p id={errorId} role="alert" className="text-sm text-danger-600">
             {errorMessage}
           </p>
         ) : null}
       </div>
     );
   }
   ```
2. **Direct `<Context>` Rendering**: Render `<AuthContext value={session}>{children}</AuthContext>` instead of `<AuthContext.Provider>`.
3. **`useActionState` & `useOptimistic`**: Use for progressive form actions and immediate optimistic UI feedback with automatic pending state tracking (`isPending`) and rollback on failure.
4. **`use()`**: Read promises (created outside render, e.g., cached or from a parent/loader) or conditional contexts cleanly without breaking hook ordering rules.
5. **`useEffectEvent` (React 19.2+)**: Extract non-reactive callbacks (like analytics/logging or reading latest props inside a socket subscription) out of `useEffect` dependency arrays without disabling `react-hooks/exhaustive-deps`.

### React Compiler Purity Rules

Design every component and hook to satisfy the **Rules of React** so the React Compiler can optimize automatically without manual `useMemo`/`useCallback` clutter:
- Never mutate props, state objects, or arrays in place during render (always return new references).
- Never read or write `ref.current` during render (only inside event handlers or effects).
- Never call hooks conditionally or dynamically create component functions inside another component's body (`function Parent() { function Child() {} ... }` destroys subtree identity on every render!).

---

## 4. Hook Discipline: Eliminating Abusive `useEffect`

`useEffect` is an **escape hatch to synchronize React with an external system** (DOM APIs, `ResizeObserver`, WebSockets, third-party map/chart widgets, browser timers). It is **not** a lifecycle callback for business logic.

| Anti-Pattern (`useEffect` Abuse) | Idiomatic React 19 Replacement |
| :--- | :--- |
| Computing derived state (`useEffect(() => setFullName(a + b), [a, b])`) | Compute directly during render: `const fullName = `${a} ${b}`;` |
| Resetting form/local state when an `id` prop changes | Pass a React `key={itemId}` to the child component so React mounts fresh state cleanly |
| Executing mutations or notifications in an effect when a state flag toggles | Run the mutation or toast directly inside the user's event handler (`onClick` / `onSubmit`) |
| Fetching server data manually inside `useEffect` with `useState` | Use **TanStack Query v5** (`useQuery` / `useSuspenseQuery`) with `AbortSignal` |
| Subscribing to `window.matchMedia`, `navigator.onLine`, or external stores in `useEffect` | Use `useSyncExternalStore(subscribe, getSnapshot)` |
| Suppressing `eslint-disable-next-line react-hooks/exhaustive-deps` | Fix the dependency model, derive during render, or extract non-reactive reads via `useEffectEvent` |

### Legitimate `useEffect` with Mandatory Cleanup

```typescript
export function useDocumentTitle(title: string): void {
  useEffect(() => {
    const previousTitle = document.title;
    document.title = title;
    return () => {
      document.title = previousTitle;
    };
  }, [title]);
}
```

---

## 5. Error Boundaries Hierarchy

An unhandled render exception must never white-screen the entire application. Layer Error Boundaries intentionally:

1. **Root App Boundary**: Catches catastrophic shell crashes; renders a static, zero-dependency recovery screen ("Reload application") and dispatches PII-redacted telemetry.
2. **Route-Level Boundaries (`errorElement` / `ErrorBoundary`)**: Isolates broken routes inside React Router v7 while keeping navigation chrome functional.
3. **Feature / Widget Boundaries**: Wraps independent dashboard panels, charts, or `Suspense` boundaries together with TanStack Query's `QueryErrorResetBoundary`:

```tsx
import { QueryErrorResetBoundary } from '@tanstack/react-query';
import { ErrorBoundary, type FallbackProps } from 'react-error-boundary';

function FeatureErrorFallback({ error, resetErrorBoundary }: FallbackProps) {
  return (
    <section role="alert" className="rounded-lg border border-danger-300 bg-danger-50 p-4">
      <h2 className="text-base font-semibold text-danger-900">Unable to load billing summary</h2>
      <p className="mt-1 text-sm text-danger-800">
        {error instanceof Error ? error.message : 'An unexpected error occurred.'}
      </p>
      <button
        type="button"
        onClick={resetErrorBoundary}
        className="mt-3 min-h-10 rounded-md bg-danger-700 px-4 text-sm font-medium text-white"
      >
        Try again
      </button>
    </section>
  );
}

export function ResilientFeatureBoundary({
  children,
  resetKey,
}: {
  readonly children: React.ReactNode;
  readonly resetKey: string;
}) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          onReset={reset}
          resetKeys={[resetKey]}
          FallbackComponent={FeatureErrorFallback}
          onError={(err) => reportClientError(err, { boundary: 'billing-summary' })}
        >
          {children}
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}
```
