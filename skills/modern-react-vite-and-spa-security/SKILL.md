---
name: modern-react-vite-and-spa-security
description: >-
  Use this skill when configuring, optimizing, or hardening Vite 8+ React SPAs for production:
  Rolldown code-splitting (build.rolldownOptions.output.codeSplitting.groups), bundle budgets,
  self-hosted WOFF2/variable fonts, Core Web Vitals, vite:preloadError stale-chunk recovery,
  S3/CloudFront CSP and Cache-Control readiness, zero secrets in VITE_* env vars, auth token
  hygiene, and client-side PII protection.
---

# Modern Vite 8+ Builds, Performance & SPA Security

This skill guides production build engineering with **Vite 8+ (Rolldown)** and security hardening for static React SPAs deployed on object storage and CDNs (such as **AWS S3 + CloudFront**).

## Key Capabilities & Reference Guides

1. **Vite 8+ Rolldown Code-Splitting, Bundle Budgets & Self-Hosted Fonts**:
   - Configure unified **Rolldown** chunking via `build.rolldownOptions.output.codeSplitting.groups` (migrating away from deprecated `build.rollupOptions` and `manualChunks`) and strip `console`/`debugger` cleanly in production.
   - Enforce deterministic compressed bundle budgets in CI and eliminate barrel-file bloat.
   - Self-host fonts (`@fontsource-variable/*` or local WOFF2 subsets) with `font-display: swap` and preloading — eliminating third-party font CDN latency, privacy leaks, and CSP exemptions.
   - Protect Core Web Vitals (LCP, INP, CLS) and register `vite:preloadError` recovery for seamless zero-downtime S3/CloudFront rollouts.
   - See full guide: [Vite 8+ Rolldown, Budgets & Self-Hosted Assets Guide](./references/vite_8_rolldown_and_budgets.md).

2. **S3/CloudFront CSP Readiness, Secrets & Client-Side PII Hygiene**:
   - Keep `index.html` and components free of inline `<script>` tags and inline event handlers so CloudFront Response Headers Policies can enforce strict `script-src 'self'`, `object-src 'none'`, and `frame-ancestors 'none'` without `'unsafe-inline'`.
   - Separate CloudFront cache lifetimes: `index.html` (`no-cache`) vs. content-hashed `/assets/*` (`public, max-age=31536000, immutable`) behind S3 Origin Access Control (OAC).
   - Enforce zero-trust client hygiene: zero secrets in `VITE_*` variables, BFF `HttpOnly` cookie auth (or memory-only short-lived tokens — never `localStorage`), zero PII in URLs/`localStorage`/console/telemetry, and DOMPurify sanitization for unavoidable rich HTML.
   - See full guide: [S3/CloudFront CSP & Client-Side Security Hygiene Guide](./references/spa_csp_cloudfront_and_pii_hygiene.md).

## Release Readiness Workflow

1. **Configure Rolldown Chunking**: Group stable runtime vendors (`react-vendor`, `router-query`) and verify route-level lazy chunks emit separately.
2. **Audit Bundle & Fonts**: Verify compressed initial JS/CSS budgets pass CI thresholds and zero external font CDN requests exist in built HTML/CSS.
3. **Verify Static CSP Compatibility**: Inspect `dist/index.html` for inline scripts/handlers and verify the app runs cleanly under strict `script-src 'self'` headers in `vite preview` + Playwright.
4. **Scan Client Boundaries**: Confirm zero secrets in `VITE_*`, zero PII in URLs/`localStorage`, and PII scrubbing enabled on telemetry reporters.
5. **Verify Cache & Preload Recovery**: Confirm S3/CloudFront `Cache-Control` split (`index.html` vs. `/assets/*`) and `vite:preloadError` reload guard.

## Quick Verification Checklist

- [ ] Does `vite.config.ts` use Vite 8+ `build.rolldownOptions.output.codeSplitting.groups` (no deprecated `rollupOptions` / `manualChunks`)?
- [ ] Are compressed initial bundle budgets enforced in CI?
- [ ] Are all web fonts self-hosted (WOFF2 / `@fontsource-variable/*`) with zero Google Fonts / external CDN requests?
- [ ] Is `vite:preloadError` handled with a single-retry reload guard to recover from stale chunks after S3 deploys?
- [ ] Is `dist/index.html` 100% free of inline `<script>` tags and inline event handlers for strict CloudFront `script-src 'self'` CSP?
- [ ] Are zero secrets/API keys exposed via `VITE_*`, and zero PII or long-lived tokens stored in `localStorage`, URLs, or console logs?
