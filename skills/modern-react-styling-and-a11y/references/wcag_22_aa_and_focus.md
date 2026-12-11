# WCAG 2.2 AA, Async Focus Management, Focus Traps & `aria-live`

Accessibility is a structural engineering requirement, not a post-release QA checklist. Modern React SPAs must meet **WCAG 2.2 Level AA** across semantics, keyboard ergonomics, asynchronous UI updates, dialog focus management, and assistive announcements.

---

## 1. Semantic HTML & WCAG 2.2 AA Criteria

1. **Landmarks & Skip Link**: Every page exposes `<header>`, `<nav aria-label="...">`, `<main id="main-content" tabIndex={-1}>`, and `<footer>`, preceded by a visually hidden-until-focused `<a href="#main-content">Skip to main content</a>`.
2. **Native Interactive Elements**: Use `<button type="button">` for actions and `<a href>` / `<Link>` for navigation. Never attach `onClick` handlers to `<div>` or `<span>`.
3. **Color Contrast**: Text contrast `>= 4.5:1` (normal) / `>= 3:1` (large text and UI component boundaries/focus indicators).
4. **WCAG 2.2 Level AA Additions**:
   - **2.4.11 Focus Not Obscured (Minimum)**: Ensure focused elements are never hidden behind sticky headers, cookie banners, or floating footers (configure `scroll-padding-top` / `scroll-margin-top`).
   - **2.4.13 Focus Appearance & 2.4.7 Focus Visible**: Keep a high-contrast `:focus-visible` indicator (`>= 2px` solid outline, `>= 3:1` contrast). Never write `outline-none` without an equally visible replacement.
   - **2.5.7 Dragging Movements**: Every drag-and-drop interaction (kanban cards, column reorder, sliders) must expose a single-pointer/keyboard alternative (e.g., "Move up" / "Move down" buttons).
   - **2.5.8 Target Size (Minimum)**: Interactive hit targets must be at least `24×24 CSS px` (prefer `min-h-10 min-w-10` / `40–44px` on primary touch controls) unless adequate spacing exception applies.
   - **3.3.7 Redundant Entry**: Auto-populate previously entered data within multi-step flows.
   - **3.3.8 Accessible Authentication (Minimum)**: Never block paste (`onPaste` preventDefault) on password/OTP fields; support password managers (`autocomplete="current-password"`, `autocomplete="one-time-code"`) and passkeys without cognitive puzzles.

---

## 2. Asynchronous Focus Management

SPAs mutate the DOM asynchronously without browser navigation cues. Explicitly direct focus in four core scenarios:

| Async Event | Required Focus Behavior |
| :--- | :--- |
| **SPA Route Change** | Move focus to `<main id="main-content" tabIndex={-1}>` or the new route's `<h1>` (`tabIndex={-1}`), skipping initial mount. |
| **List Item Deleted** | Move focus to the **next sibling** item's action button; if deleted item was last, focus the **previous sibling**; if list is now empty, focus the empty-state heading or "Add item" button. |
| **Form Submission Failure** | Focus an accessible **Error Summary** banner (`role="alert"`, `tabIndex={-1}`) listing links to each invalid field, or focus the first invalid input (`aria-invalid="true"`). |
| **Async Panel / Step Loaded** | When an async step or drawer content finishes loading after a user action, focus its heading (`tabIndex={-1}`) rather than leaving focus stranded on `document.body`. |

```tsx
// Focus management hook for async deletion fallback
export function focusFallbackAfterDelete(
  remainingIds: readonly string[],
  deletedIndex: number,
  getElementById: (id: string) => HTMLElement | null,
  emptyFallbackEl: HTMLElement | null,
): void {
  const nextTargetId = remainingIds[deletedIndex] ?? remainingIds[deletedIndex - 1];
  const target = nextTargetId ? getElementById(nextTargetId) : emptyFallbackEl;
  target?.focus();
}
```

---

## 3. Accessible Focus Trap & Focus Restoration (Modals / Drawers)

Prefer the native HTML `<dialog>` element (`dialog.showModal()`) — which gives browser-native top-layer rendering, background inertness, and `Escape` handling — or a battle-tested accessible primitive (e.g., Radix UI / React Aria). When implementing a custom dialog wrapper, enforce **all four invariants**:

1. Background content is marked `inert` (or blocked via `showModal()`).
2. `Tab` and `Shift+Tab` cycle strictly within focusable descendants of the modal.
3. Pressing `Escape` dismisses the modal cleanly.
4. Closing the modal **restores focus** to the exact trigger element that opened it.

```tsx
import { useEffect, useId, useRef, type ReactNode } from 'react';

interface ModalDialogProps {
  readonly open: boolean;
  readonly title: string;
  readonly onClose: () => void;
  readonly children: ReactNode;
}

export function ModalDialog({ open, title, onClose, children }: ModalDialogProps) {
  const dialogRef = useRef<HTMLDialogElement>(null);
  const triggerRef = useRef<HTMLElement | null>(null);
  const titleId = useId();

  useEffect(() => {
    const dialog = dialogRef.current;
    if (!dialog) return;

    if (open) {
      triggerRef.current = document.activeElement instanceof HTMLElement ? document.activeElement : null;
      if (!dialog.open) {
        dialog.showModal(); // Native focus trap + inert backdrop + top layer
      }
    } else if (dialog.open) {
      dialog.close();
      triggerRef.current?.focus(); // Guaranteed focus restoration
    }
  }, [open]);

  return (
    <dialog
      ref={dialogRef}
      aria-labelledby={titleId}
      onCancel={(event) => {
        event.preventDefault();
        onClose();
      }}
      className="m-auto w-full max-w-lg rounded-card bg-surface-0 p-6 shadow-xl backdrop:bg-ink-900/50"
    >
      <div className="flex items-start justify-between gap-4">
        <h2 id={titleId} className="text-lg font-semibold text-ink-900">
          {title}
        </h2>
        <button
          type="button"
          onClick={onClose}
          aria-label="Close dialog"
          className="inline-flex min-h-10 min-w-10 items-center justify-center rounded-md text-ink-700 hover:bg-surface-50"
        >
          ×
        </button>
      </div>
      <div className="mt-4">{children}</div>
    </dialog>
  );
}
```

---

## 4. `aria-live` Regions & Dynamic Announcements

Screen readers reliably announce live-region updates **only when the container already exists in the DOM before its text changes**.

- **Mount Live Regions Early**: Render a persistent announcer container at the shell or form level, then inject/update its message text.
- **Politeness Discipline**:
  - `aria-live="polite"` / `role="status"` (`aria-atomic="true"`): Filter result counts (`"Showing 14 invoices"`), background saves (`"Draft saved"`), route announcements, non-blocking toasts.
  - `aria-live="assertive"` / `role="alert"`: Critical session timeout, payment failure, blocking validation error summary — use sparingly so screen readers are not interrupted excessively.
- **Loading States**: Use `aria-busy="true"` on regions actively refreshing alongside a polite status announcement rather than silent spinning icons (`<svg aria-hidden="true">` for decorative icons).
