# S3/CloudFront CSP Readiness, Secrets & Client-Side PII Hygiene

A static SPA hosted on **Amazon S3 + CloudFront** has no trusted server execution environment inside the browser. Security relies on **strict Content Security Policy (CSP)**, disciplined CDN caching, zero client-side secrets, and rigorous PII minimization.

---

## 1. S3 + CloudFront CSP Readiness

### Application-Side CSP Invariants

Because S3 serves static HTML without per-request cryptographic nonces (unless injected via a CloudFront Function / Lambda@Edge), the Vite bundle itself must be **100% CSP-strict compatible**:

1. **Zero Inline `<script>` Tags in `index.html`**: Load application entry strictly via `<script type="module" src="/src/main.tsx"></script>` (which compiles to `/assets/index-<hash>.js` under `'self'`).
2. **Zero Inline Event Handlers & Zero `eval()`**: Never use `onclick="..."`, `new Function()`, or `eval()`. Avoid libraries that rely on runtime code evaluation.
3. **Clean `style-src`**: Tailwind CSS v4 compiles utilities into static external CSS under `/assets/*.css` (`style-src 'self'`). Avoid dynamic `style={{ ... }}` attributes when CSS classes or CSS custom properties suffice; if third-party components require inline style attributes, scope narrowly (`style-src-attr 'unsafe-inline'` while keeping `style-src-elem 'self'`) instead of weakening `script-src`.
4. **Zero Third-Party Font/Asset Leaks**: Self-hosted fonts and bundled assets allow strict `font-src 'self'` and narrow `img-src` / `connect-src`.

### Recommended CloudFront Response Headers Policy

Configure these HTTP security headers directly on the CloudFront distribution's Response Headers Policy (prefer HTTP headers over `<meta http-equiv="Content-Security-Policy">` because `frame-ancestors` and reporting directives are ignored in `<meta>` tags):

```http
Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data: https://cdn.example.com; font-src 'self'; connect-src 'self' https://api.example.com; manifest-src 'self'; worker-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
Cross-Origin-Opener-Policy: same-origin
```

### S3 + CloudFront Caching & Origin Posture

| Resource Pattern | `Cache-Control` Header | Rationale |
| :--- | :--- | :--- |
| `/index.html` (and `/manifest.webmanifest`) | `public, max-age=0, must-revalidate` (or `no-cache`) | Ensures browsers pick up new Vite asset hashes immediately after deploy |
| `/assets/*` (content-hashed JS, CSS, WOFF2, images) | `public, max-age=31536000, immutable` | Permanent CDN & browser caching with zero revalidation latency |

- Keep the S3 bucket **100% private** using **CloudFront Origin Access Control (OAC)** — zero public S3 bucket ACLs or website endpoints.
- Configure SPA history fallback cleanly (CloudFront Function rewriting extensionless client routes to `/index.html` rather than blindly remapping global S3 404s, which masks missing `/assets/*` JS chunks as `200 text/html`!).

---

## 2. Client-Side Secrets & Auth Token Hygiene

1. **Every `VITE_*` Variable Is Public**: Anything prefixed with `VITE_` is embedded verbatim in `dist/assets/*.js`. Never place private API keys, OAuth client secrets, webhook signing secrets, or AWS credentials in `.env` files exposed to Vite. Only store public configuration (API base URL, public OAuth client ID, public telemetry DSN, environment label).
2. **Authentication Token Discipline**:
   - **Preferred (Gold Standard)**: Use a **Backend-for-Frontend (BFF)** issuing `HttpOnly; Secure; SameSite=Lax` (or `Strict`) session cookies with CSRF protection. JavaScript never touches session tokens.
   - **Fallback (Pure OAuth2 PKCE SPA)**: Keep short-lived access tokens strictly **in-memory** (JavaScript closure/module memory — never `localStorage` or `sessionStorage`, which any XSS payload can exfiltrate persistently).
3. **XSS & HTML Sanitization**: Never use `dangerouslySetInnerHTML`. If rendering user- or CMS-authored HTML is an unavoidable product requirement, sanitize strictly with `DOMPurify.sanitize(html, { USE_PROFILES: { html: true } })` inside an isolated wrapper component and enable **Trusted Types** where supported.
4. **External Links**: Always add `rel="noopener noreferrer"` on external `target="_blank"` anchors and validate dynamic URLs (`https:` / `mailto:` allowlist) to block `javascript:` URI injection.

---

## 3. Client-Side PII Hygiene & Safe Telemetry

Never allow Personally Identifiable Information (emails, full names, national IDs/CPFs/SSNs, phone numbers, addresses, payment details, bearer tokens) to leak across browser surfaces:

| Surface | Mandatory Hygiene Rule |
| :--- | :--- |
| **URL Path & Query Strings** | Use opaque UUIDs/slugs (`/customers/9b1deb4d-...`), never `/customers/jane@example.com` or `?cpf=...`. |
| **`localStorage` / `sessionStorage`** | Store strictly non-sensitive UI preferences (`theme`, `sidebarCollapsed`, `locale`). Zero PII, zero auth tokens, zero cached API payloads. |
| **Console Output** | Zero `console.log(user)` in code; strip `console` and `debugger` in Vite 8 Rolldown production builds. |
| **Error Telemetry & Analytics** | Scrub sensitive keys (`authorization`, `cookie`, `email`, `cpf`, `password`, `token`, `document`) in a centralized `beforeSend` sanitizer before dispatching errors to Sentry/Datadog/OpenTelemetry. |
| **Session End / Logout** | Call `queryClient.cancelQueries()`, `queryClient.getMutationCache().clear()`, `queryClient.clear()`, and clear in-memory auth state immediately on logout or tenant switch. |
