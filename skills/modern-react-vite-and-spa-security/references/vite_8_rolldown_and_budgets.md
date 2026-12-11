# Vite 8+ Rolldown Code-Splitting, Bundle Budgets & Self-Hosted Fonts

Vite 8 unifies development and production bundling on **Rolldown** (Rust-based bundler), replacing the legacy esbuild + Rollup pipeline. Modern SPA builds leverage native Rolldown `codeSplitting.groups`, strict compressed bundle budgets, self-hosted fonts, and stale-chunk deploy recovery.

---

## 1. Vite 8+ Production Configuration (`vite.config.ts`)

Use `build.rolldownOptions` instead of deprecated `build.rollupOptions`, and `output.codeSplitting.groups` instead of dropped/deprecated `manualChunks`:

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig(({ mode }) => ({
  plugins: [react(), tailwindcss()],
  build: {
    target: 'es2024',
    sourcemap: mode === 'production' ? 'hidden' : true, // Upload hidden sourcemaps to telemetry, never expose publicly
    chunkSizeWarningLimit: 250, // kB uncompressed warning guardrail
    rolldownOptions: {
      output: {
        minify: {
          compress: {
            drop: mode === 'production' ? ['console', 'debugger'] : [],
          },
        },
        codeSplitting: {
          groups: [
            {
              name: 'react-vendor',
              test: /node_modules[\\/](?:react|react-dom|scheduler)[\\/]/,
              priority: 30,
            },
            {
              name: 'router-query',
              test: /node_modules[\\/](?:react-router|@tanstack[\\/]react-query)[\\/]/,
              priority: 20,
            },
            {
              name: 'validation',
              test: /node_modules[\\/]zod[\\/]/,
              priority: 15,
            },
          ],
        },
      },
    },
  },
}));
```

### Key Vite 8+ Practices

- **Hidden Sourcemaps in Production**: Use `sourcemap: 'hidden'` so error trackers can symbolicate stack traces without exposing original source code via `//# sourceMappingURL=` comments on public CloudFront buckets.
- **Avoid Over-Fragmentation**: Group stable high-cache-hit runtimes (`react-vendor`, `router-query`) while letting React Router v7 per-route `lazy` imports isolate feature chunks organically.
- **Eliminate Barrel Tree-Shaking Hazards**: Never import a single icon or helper from an un-tree-shakeable barrel re-exporting an entire library.

---

## 2. Deterministic Bundle Budgets

Treat bundle size as a **blocking CI quality gate**, measured on **compressed (gzip / brotli)** transfer sizes rather than raw bytes alone:

| Artifact Class | Recommended Budget (Gzipped) | Action on Breach |
| :--- | :--- | :--- |
| Initial Entry JS (`index` + `react-vendor` + `router-query`) | `<= 180 kB` (hard fail `> 220 kB`) | Split non-critical providers, lazy-load heavy charts/editors, audit dependencies |
| Initial Entry CSS | `<= 25 kB` | Audit Tailwind v4 unused custom CSS and font face bloat |
| Individual Lazy Route Chunk | `<= 75 kB` | Split sub-tabs/modals or defer heavy libraries with `import()` |
| Total Critical Fonts (Above-the-Fold WOFF2) | `<= 60 kB` | Subset Latin glyph ranges, use a single variable WOFF2 file |

Enforce via `size-limit` or a deterministic CI check script running over `dist/assets/*.js` and `dist/assets/*.css` right after `vite build`.

---

## 3. Self-Hosted Fonts (Zero External Font CDNs)

Never load fonts from `fonts.googleapis.com` or third-party CDNs:
- Eliminates extra DNS + TLS handshakes on the critical LCP path.
- Prevents end-user IP address leakage to third-party domains (GDPR/LGPD compliance).
- Keeps CloudFront CSP `font-src 'self'` and `style-src 'self'` hermetically sealed.

### Idiomatic Setup with `@fontsource-variable/*`

```typescript
// src/main.tsx (imported once before app.css)
import '@fontsource-variable/inter/wght.css';
import './styles/app.css';
```

- Ship **WOFF2 only** (universal modern browser support) and subset to required unicode ranges (`latin`, `latin-ext`).
- Set `font-display: swap` (or `optional` for zero-CLS body copy) and preload only the primary variable WOFF2 asset in `index.html`:
  ```html
  <link rel="preload" href="/assets/inter-latin-wght-normal.woff2" as="font" type="font/woff2" crossorigin />
  ```

---

## 4. Stale-Chunk Recovery (`vite:preloadError`) After Atomic S3 Deploys

When a user keeps an older SPA tab open across a new S3/CloudFront deployment, navigating to a lazy route may request a superseded hashed chunk and fail with a MIME/404 preload error. Register a loop-safe reload guard in `src/main.tsx`:

```typescript
// src/main.tsx
const PRELOAD_RELOAD_KEY = 'app:vite-preload-reloaded';

window.addEventListener('vite:preloadError', (event) => {
  event.preventDefault();
  // Guard against infinite reload loops using sessionStorage (non-PII operational flag)
  if (!sessionStorage.getItem(PRELOAD_RELOAD_KEY)) {
    sessionStorage.setItem(PRELOAD_RELOAD_KEY, '1');
    window.location.reload();
  }
});

// Clear the flag after successful app bootstrap
sessionStorage.removeItem(PRELOAD_RELOAD_KEY);
```
