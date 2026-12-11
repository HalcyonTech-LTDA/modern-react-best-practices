# Vitest v5, React Testing Library, MSW v2 & Playwright E2E

Modern React test suites must be **fast, deterministic, behavior-oriented, and aligned with accessibility**. Avoid testing internal state, mocking TanStack Query hooks directly, or relying on flaky timeouts.

---

## 1. Vitest v5 & `@vitest/coverage-v8` Configuration

Vitest v5 requires **Node.js `>= 22.12.0`** and **Vite `>= 6.4.0`** (pairing seamlessly with Vite 8+). Key Vitest v5 behaviors to design around:
- `clearMocks` defaults to `true` (mock call history clears automatically before every test).
- Unawaited async assertions (`expect(promise).resolves...` without `await`) fail outright instead of warning.
- `vi.mock()`, `vi.unmock()`, and `vi.hoisted()` must live strictly at module top level.
- Default coverage and artifact outputs consolidate under `.vitest/` (add `.vitest/` to `.gitignore`).
- `coverage.include` and `coverage.exclude` match **relative paths from project root** strictly (no implicit substring `contains`).

### `vitest.config.ts`

```typescript
import { defineConfig, mergeConfig } from 'vitest/config';
import viteConfig from './vite.config';

export default mergeConfig(
  viteConfig({ mode: 'test', command: 'serve' }),
  defineConfig({
    test: {
      environment: 'jsdom',
      setupFiles: ['./src/test/setup.ts'],
      restoreMocks: true,
      coverage: {
        provider: 'v8',
        reporter: ['text', 'lcov', 'json-summary'],
        include: ['src/**/*.{ts,tsx}'],
        exclude: [
          'src/**/*.d.ts',
          'src/**/*.test.{ts,tsx}',
          'src/test/**',
          'src/shared/api/schema.generated.d.ts',
          'src/main.tsx',
        ],
        thresholds: {
          lines: 80,
          branches: 80,
          functions: 80,
          statements: 80,
        },
        // Vitest 5.1+: use ignoreNode if React Compiler emits synthetic memoization cache branches
      },
    },
  }),
);
```

### Test Setup with MSW v2 & RTL Cleanup (`src/test/setup.ts`)

```typescript
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterAll, afterEach, beforeAll } from 'vitest';
import { server } from './mswServer';

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => {
  cleanup();
  server.resetHandlers();
});
afterAll(() => server.close());
```

Setting `onUnhandledRequest: 'error'` guarantees zero accidental real network calls and catches unexpected API requests immediately.

---

## 2. React Testing Library + `@testing-library/user-event` + MSW v2

Test what the user sees and interacts with through **accessible roles and labels**, using a fresh `QueryClient` and `userEvent.setup()` per test:

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { http, HttpResponse } from 'msw';
import { createMemoryRouter, RouterProvider } from 'react-router';
import { describe, expect, it } from 'vitest';
import { server } from '../../../test/mswServer';
import { InvoiceDetailPage } from './InvoiceDetailPage';

function renderWithProviders(ui: React.ReactElement, initialEntries = ['/invoices/inv-1']) {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false, gcTime: 0 },
      mutations: { retry: false, gcTime: 0 },
    },
  });

  const router = createMemoryRouter([{ path: '/invoices/:invoiceId', element: ui }], {
    initialEntries,
  });

  return render(
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
    </QueryClientProvider>,
  );
}

describe('InvoiceDetailPage', () => {
  it('displays formatted BigInt monetary total and voids invoice on confirmation', async () => {
    const user = userEvent.setup();

    server.use(
      http.get('https://api.example.com/v1/invoices/inv-1', () =>
        HttpResponse.json({
          id: '550e8400-e29b-41d4-a716-446655440000',
          customerEmail: 'billing@acme.test',
          status: 'ISSUED',
          currency: 'USD',
          totalDecimal: '1250.50',
          issuedAt: '2026-10-01T12:00:00Z',
        }),
      ),
      http.post('https://api.example.com/v1/invoices/inv-1/void', () =>
        HttpResponse.json({ status: 'VOIDED' }),
      ),
    );

    renderWithProviders(<InvoiceDetailPage invoiceId="inv-1" />);

    expect(await screen.findByText('$1,250.50')).toBeVisible();

    await user.click(screen.getByRole('button', { name: /void invoice/i }));
    await user.click(screen.getByRole('button', { name: /confirm void/i }));

    expect(await screen.findByRole('status')).toHaveTextContent(/invoice voided/i);
  });
});
```

### RTL Anti-Patterns to Reject

- Never assert on CSS classes (`expect(el).toHaveClass('text-red-500')`) or internal component state.
- Never use `fireEvent.click` when `userEvent.click` accurately simulates pointer, focus, and keyboard events.
- Never mock `useQuery` / `useMutation` directly — intercept HTTP requests with MSW v2 so serialization, Zod v4 validation, `AbortSignal`, and cache invalidation are genuinely verified.

---

## 3. Playwright E2E + `@axe-core/playwright` WCAG 2.2 AA Gates

Run Playwright against the built Vite 8 preview server (`vite preview`) so E2E verifies real chunk splitting, self-hosted fonts, and production routing:

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: Boolean(process.env['CI']),
  retries: process.env['CI'] ? 2 : 0,
  reporter: [['html', { open: 'never' }], ['junit', { outputFile: '.vitest/playwright-junit.xml' }]],
  use: {
    baseURL: 'http://127.0.0.1:4173',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'mobile-chrome', use: { ...devices['Pixel 7'] } },
  ],
  webServer: {
    command: 'npm run preview -- --host 127.0.0.1 --port 4173',
    url: 'http://127.0.0.1:4173',
    reuseExistingServer: !process.env['CI'],
  },
});
```

### Automated WCAG 2.2 AA Assertion in E2E

```typescript
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';

test('invoices page meets WCAG 2.2 AA and supports keyboard dialog flow', async ({ page }) => {
  await page.goto('/invoices');
  await expect(page.getByRole('heading', { name: /invoices/i })).toBeVisible();

  const accessibilityScanResults = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21aa', 'wcag22aa'])
    .analyze();

  expect(accessibilityScanResults.violations).toEqual([]);

  // Keyboard-only dialog open + Escape focus restoration check
  const createBtn = page.getByRole('button', { name: /new invoice/i });
  await createBtn.focus();
  await page.keyboard.press('Enter');
  await expect(page.getByRole('dialog', { name: /create invoice/i })).toBeVisible();

  await page.keyboard.press('Escape');
  await expect(page.getByRole('dialog')).toBeHidden();
  await expect(createBtn).toBeFocused();
});
```

- **Zero `page.waitForTimeout()`**: Rely exclusively on Playwright's auto-retrying web-first assertions (`toBeVisible`, `toHaveText`, `toBeFocused`) and explicit network/DOM milestones.
