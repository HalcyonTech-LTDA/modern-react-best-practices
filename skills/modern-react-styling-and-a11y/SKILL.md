---
name: modern-react-styling-and-a11y
description: >-
  Use this skill when authoring, styling, or auditing React UI components with Tailwind CSS v4 and
  WCAG 2.2 AA accessibility: @tailwindcss/vite integration, CSS-first @import "tailwindcss" and @theme
  design tokens, native @container queries, semantic HTML, WCAG 2.2 criteria (Focus Not Obscured,
  24x24px Target Size, Accessible Auth), async focus management, focus traps with focus restoration,
  and persistent aria-live regions.
---

# Modern Tailwind CSS v4 & WCAG 2.2 AA Accessibility

This skill establishes CSS-first styling architecture with **Tailwind CSS v4** and accessible-by-construction interfaces complying with **WCAG 2.2 Level AA**.

## Key Capabilities & Reference Guides

1. **Tailwind CSS v4 (`@tailwindcss/vite`, `@theme` CSS-First & `@container`)**:
   - Configure Tailwind v4 exclusively via `@tailwindcss/vite` and `@import "tailwindcss";` — zero legacy `tailwind.config.js` / `postcss.config.js` boilerplate.
   - Define design tokens (colors, typography, spacing, radii, shadows, z-index) in CSS-first `@theme { ... }` blocks with semantic dark-mode and high-contrast custom properties.
   - Build layout-agnostic components with native `@container` queries (`@container`, `@container/<name>`, `@sm:`, `@md:`) rather than coupling reusable widgets to viewport breakpoints.
   - Enforce deterministic class variant maps (never dynamic string interpolation that defeats static extraction) and `motion-safe:`/`motion-reduce:`/`forced-colors:` hygiene.
   - See full guide: [Tailwind CSS v4 CSS-First Guide](./references/tailwind_v4_css_first.md).

2. **WCAG 2.2 AA, Async Focus Management, Focus Traps & `aria-live`**:
   - Lead with semantic HTML (`<header>`, `<nav>`, `<main>`, `<button>`, `<a>`, `<dialog>`, `<label>`/`aria-describedby`/`aria-invalid`) before ARIA attributes.
   - Satisfy WCAG 2.2 AA requirements: Focus Not Obscured (`2.4.11`), Focus Appearance (`2.4.13`), Dragging Movements (`2.5.7`), Target Size Minimum `24×24px` (`2.5.8`), Redundant Entry (`3.3.7`), and Accessible Authentication (`3.3.8`).
   - Implement deterministic async focus management (route navigation, loading-to-loaded transitions, deleted list items), accessible modal/drawer focus traps with `Escape` + focus restoration, and persistently mounted `aria-live` regions.
   - See full guide: [WCAG 2.2 AA & Focus Architecture Guide](./references/wcag_22_aa_and_focus.md).

## Styling & A11y Audit Workflow

1. **Tokens First**: Verify all colors, typography, and spacing originate from `@theme` CSS tokens rather than ad-hoc hex/pixel arbitrary values.
2. **Container Responsiveness**: Replace viewport-coupled breakpoints inside reusable cards/panels with `@container` queries.
3. **Semantics & Keyboard Walkthrough**: Tab through the entire flow with zero mouse usage — verify focus order, `:focus-visible` contrast (`>= 3:1`), `scroll-margin-top` around sticky headers, and `>= 24×24px` target sizing.
4. **Modals & Async Regions**: Verify dialogs trap focus, make background `inert`, close on `Escape`, restore focus to the trigger, and announce async status/errors via mounted `aria-live` regions.
5. **Automated Regression Gate**: Run `@axe-core/playwright` with `wcag22aa` tags in E2E tests.

## Quick Verification Checklist

- [ ] Is `@tailwindcss/vite` used with `@import "tailwindcss";` and `@theme` tokens (zero `tailwind.config.js`)?
- [ ] Do reusable layout-agnostic components use native `@container` queries where appropriate?
- [ ] Are dynamic class names resolved through static lookup maps (zero ``bg-${color}-500`` interpolation)?
- [ ] Are all interactive elements native `<button>` / `<a>` / `<input>` controls with `>= 24×24px` target area and visible `:focus-visible` outlines?
- [ ] Does sticky chrome set `scroll-margin-top` so focused elements are never obscured (WCAG 2.4.11)?
- [ ] Do modals/drawers trap focus, close on `Escape`, inert background content, and restore focus to the trigger element?
- [ ] Are `aria-live="polite"` / `role="status"` and `aria-live="assertive"` / `role="alert"` containers mounted in the DOM *before* status text updates?
