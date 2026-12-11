# Tailwind CSS v4: `@tailwindcss/vite`, `@theme` CSS-First & `@container`

Tailwind CSS v4 replaces JavaScript configuration (`tailwind.config.js`) with a native high-speed CSS-first engine integrated directly into Vite via `@tailwindcss/vite`.

---

## 1. Vite Integration & CSS-First `@theme` Setup

### `vite.config.ts`

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

### Design Tokens via `@theme` (`src/styles/app.css`)

```css
@import "tailwindcss";

/* Optional dark mode toggle strategy (class or data attribute alongside system preference) */
@custom-variant dark (&:where([data-theme="dark"], [data-theme="dark"] *));

@theme {
  /* Self-hosted font stacks */
  --font-sans: "Inter Variable", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono Variable", ui-monospace, SFMono-Regular, monospace;

  /* Semantic brand & surface palette (OKLCH for perceptual contrast predictability) */
  --color-brand-50: oklch(0.97 0.02 250);
  --color-brand-600: oklch(0.55 0.21 255);
  --color-brand-700: oklch(0.47 0.20 255);

  --color-surface-0: oklch(1 0 0);
  --color-surface-50: oklch(0.98 0.004 250);
  --color-surface-200: oklch(0.90 0.008 250);

  --color-ink-900: oklch(0.20 0.02 255);
  --color-ink-700: oklch(0.38 0.02 255);
  --color-ink-600: oklch(0.47 0.02 255);

  --color-danger-50: oklch(0.97 0.02 20);
  --color-danger-200: oklch(0.88 0.07 20);
  --color-danger-300: oklch(0.79 0.12 20);
  --color-danger-600: oklch(0.55 0.22 25);
  --color-danger-700: oklch(0.48 0.21 25);
  --color-danger-800: oklch(0.40 0.17 25);
  --color-danger-900: oklch(0.32 0.13 25);

  /* Radii & layout geometry */
  --radius-card: 0.75rem;
  --spacing-header: 4rem;
}

@layer base {
  html {
    font-family: var(--font-sans);
    /* Prevents sticky header from obscuring focused elements (WCAG 2.4.11) */
    scroll-padding-top: calc(var(--spacing-header) + 1rem);
  }

  :focus-visible {
    outline: 2px solid var(--color-brand-600);
    outline-offset: 2px;
  }

  @media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
      scroll-behavior: auto !important;
    }
  }
}
```

### CSS-First Rules

- **Zero `tailwind.config.js`**: Declare tokens, keyframes, and custom variants directly in CSS with `@theme`, `@keyframes`, and `@custom-variant`.
- **Semantic Tokens Over Raw Palette Leakage**: Reference `--color-ink-900`, `--color-surface-50`, `--color-brand-600` instead of scattering raw hex arbitrary values (`bg-[#123456]`).
- **Cascade Discipline**: Never put unlayered resets outside `@layer base`, as unlayered rules override Tailwind `@layer utilities`.

---

## 2. Native `@container` Queries (Built Into Tailwind v4)

Tailwind v4 supports container queries natively with **zero external plugins**. Use `@container` for reusable cards, sidebars, and dashboard widgets so components adapt to their **parent container width** rather than the browser viewport:

```tsx
export function InvoiceSummaryCard({ title, formattedTotal, status }: InvoiceSummaryCardProps) {
  return (
    <article className="@container/invoice rounded-card border border-surface-200 bg-surface-0 p-4">
      <div className="flex flex-col gap-3 @sm/invoice:flex-row @sm/invoice:items-center @sm/invoice:justify-between">
        <div className="min-w-0">
          <h3 className="truncate text-base font-semibold text-ink-900">{title}</h3>
          <p className="mt-1 font-mono text-lg font-medium text-ink-900 @md/invoice:text-xl">
            {formattedTotal}
          </p>
        </div>
        <span className="inline-flex w-fit items-center rounded-full bg-brand-50 px-3 py-1 text-xs font-medium text-brand-700">
          {status}
        </span>
      </div>
    </article>
  );
}
```

---

## 3. Static Extraction & Variant Maps

Tailwind v4 scans source files statically for complete class tokens. Never construct class names dynamically via string interpolation:

```tsx
// ❌ Anti-pattern: invisible to Tailwind v4 static scanner — styles missing in production
const badClass = `bg-${intent}-600 text-${intent}-50`;

// ✅ Idiomatic: static lookup map with full utility strings
const BUTTON_VARIANTS = {
  primary: 'bg-brand-600 text-white hover:bg-brand-700',
  danger: 'bg-danger-700 text-white hover:bg-danger-800',
  ghost: 'bg-transparent text-ink-900 hover:bg-surface-50',
} as const;

type ButtonVariant = keyof typeof BUTTON_VARIANTS;
```

- Always support `forced-colors:outline-2` and `motion-reduce:transition-none` on animated or borderless controls so Windows High Contrast and reduced-motion users keep full affordance.
