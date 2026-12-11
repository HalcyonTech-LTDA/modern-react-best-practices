# TypeScript 5.9+ Strictness, Modern ESM & `BigInt` Precision

Production React SPAs require a compiler configuration that eliminates runtime null/undefined dereferences, enforces erasable modern JavaScript semantics, and prevents floating-point corruption in financial or high-precision domains.

---

## 1. Production-Strict `tsconfig.json` (TypeScript 5.9+)

```json
{
  "compilerOptions": {
    "target": "ES2024",
    "lib": ["ES2024", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "jsx": "react-jsx",
    "noEmit": true,

    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noPropertyAccessFromIndexSignature": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,

    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "isolatedModules": true,
    "noUncheckedSideEffectImports": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

### Why These Flags Matter

| Flag | Protection Enforced |
| :--- | :--- |
| `noUncheckedIndexedAccess` | Makes `arr[i]` and `record[key]` evaluate to `T \| undefined`, eliminating silent `Cannot read properties of undefined` crashes. |
| `exactOptionalPropertyTypes` | Distinguishes omitted properties from explicit `{ prop: undefined }`, preventing subtle form/API patch payload bugs. |
| `verbatimModuleSyntax` | Forces explicit `import type { Foo }` so type-only imports never emit side-effectful runtime imports. |
| `erasableSyntaxOnly` (TS 5.8+/5.9+) | Restricts TypeScript to zero-transform erasable syntax — bans runtime `enum`, `namespace`, and constructor parameter properties so code is natively compatible with type-stripping runtimes (Node.js native TS, Vitest, Rolldown). |
| `noUncheckedSideEffectImports` | Fails compilation when a side-effect import (e.g., `import './tokens.css'`) points to a missing module. |

---

## 2. Modern ESM & `import defer` (TypeScript 5.9+)

- Always set `"type": "module"` in `package.json`. Never mix `require()` or `module.exports` in application code.
- Use explicit `import type` for types and interfaces.
- Avoid deep barrel files (`index.ts` re-exporting dozens of modules) inside feature folders when they defeat tree-shaking or create circular imports; expose only a deliberate, narrow public feature API.
- **Deferred Module Evaluation (`import defer`)**: In TypeScript 5.9+, when integrating heavy synchronous modules with top-level initialization costs (e.g., an optional telemetry/chart formatter supported by your bundler/runtime), use namespace `import defer * as mod from './heavy'` so module evaluation is deferred until first property access without turning the call site async. Note that `import defer` only accepts namespace imports (`* as ...`) and relies on target runtime/bundler support.

---

## 3. Discriminated Unions, `as const` & Zero `any` Policy

### Replace `enum` with `as const` Objects

```typescript
export const InvoiceStatus = {
  Draft: 'DRAFT',
  Issued: 'ISSUED',
  Paid: 'PAID',
  Voided: 'VOIDED',
} as const;

export type InvoiceStatus = (typeof InvoiceStatus)[keyof typeof InvoiceStatus];
```

### Exhaustive Discriminated Unions

Model mutually exclusive states with a single discriminant tag instead of bags of optional booleans (`isLoading`, `isError`, `data?`, `error?`):

```typescript
export type PaymentViewState =
  | { readonly status: 'idle' }
  | { readonly status: 'submitting'; readonly idempotencyKey: string }
  | { readonly status: 'succeeded'; readonly receiptId: string; readonly totalCents: MoneyCents }
  | { readonly status: 'failed'; readonly code: 'CARD_DECLINED' | 'NETWORK_ERROR'; readonly message: string };

export function assertNever(value: never): never {
  throw new Error(`Unhandled discriminated union member: ${JSON.stringify(value)}`);
}

export function getStatusLabel(state: PaymentViewState): string {
  switch (state.status) {
    case 'idle':
      return 'Ready to pay';
    case 'submitting':
      return 'Processing payment...';
    case 'succeeded':
      return `Receipt #${state.receiptId}`;
    case 'failed':
      return state.message;
    default:
      return assertNever(state);
  }
}
```

### Zero `any` and Zero Unsafe Casts

- Never write `as MyType` on `response.json()`, `JSON.parse()`, `localStorage.getItem()`, or `window` globals. Parse untrusted data through a **Zod v4** schema or explicit runtime type predicate (`(value: unknown): value is MyType`).
- Use `satisfies` to validate an object literal against a contract while preserving narrow literal inference:
  ```typescript
  const ROUTES = {
    home: '/',
    invoiceDetail: '/invoices/:invoiceId',
  } as const satisfies Record<string, `/${string}`>;
  ```
- Under `noUncheckedIndexedAccess`, narrow array lookups explicitly (`const first = items[0]; if (first === undefined) return null;`) rather than using non-null assertions (`items[0]!`).

---

## 4. `BigInt` for Monetary & High-Precision Values

IEEE-754 binary floating-point `number` cannot represent `0.1 + 0.2 === 0.3` accurately and loses integer precision beyond `Number.MAX_SAFE_INTEGER` (`2^53 - 1`). For financial ledgers, taxes, splits, and high-precision quantities, store integer minor units (e.g., cents, sub-cents, basis points) as **branded `BigInt`**.

### Branded Minor-Unit Domain Model

```typescript
declare const MoneyBrand: unique symbol;

export type MinorUnits = bigint & { readonly [MoneyBrand]: 'MinorUnits' };

export interface Money {
  readonly amount: MinorUnits;
  readonly currency: 'BRL' | 'USD' | 'EUR';
  readonly scale: 2; // 10^2 minor units per major unit
}

export function minorUnits(value: bigint): MinorUnits {
  return value as MinorUnits; // Isolated single constructor for nominal branding
}

export function addMoney(a: Money, b: Money): Money {
  if (a.currency !== b.currency || a.scale !== b.scale) {
    throw new RangeError(`Currency/scale mismatch: ${a.currency} vs ${b.currency}`);
  }
  return { ...a, amount: minorUnits(a.amount + b.amount) };
}

/**
 * Splits a monetary amount across integer weights with zero rounding loss
 * using the largest-remainder method.
 */
export function allocateMoney(money: Money, weights: readonly bigint[]): readonly Money[] {
  const totalWeight = weights.reduce((acc, w) => acc + w, 0n);
  if (totalWeight <= 0n) {
    throw new RangeError('Allocation weights must sum to a positive integer');
  }

  let remainder = money.amount;
  const shares = weights.map((weight) => {
    const share = (money.amount * weight) / totalWeight;
    remainder -= share;
    return share;
  });

  const step = remainder >= 0n ? 1n : -1n;
  for (let i = 0; remainder !== 0n && i < shares.length; i++) {
    const current = shares[i];
    if (current !== undefined) {
      shares[i] = current + step;
      remainder -= step;
    }
  }

  return shares.map((share) => ({ ...money, amount: minorUnits(share) }));
}
```

### Safe JSON Serialization & `Intl.NumberFormat` Formatting

`JSON.stringify()` throws `TypeError: Do not know how to serialize a BigInt`, and casting large `BigInt` values via `Number(amount) / 100` silently loses precision. Always transport exact values as **decimal or integer strings** over JSON and format via `Intl.NumberFormat` using string-decimal formatting:

```typescript
export function parseDecimalToMinorUnits(decimalString: string, scale = 2): MinorUnits {
  const match = /^(-?)(\d+)(?:\.(\d+))?$/.exec(decimalString.trim());
  if (!match) {
    throw new SyntaxError(`Invalid decimal amount: "${decimalString}"`);
  }
  const [, sign, whole = '0', fraction = ''] = match;
  if (fraction.length > scale) {
    throw new RangeError(`Amount "${decimalString}" exceeds scale ${scale}`);
  }
  const padded = fraction.padEnd(scale, '0');
  const raw = BigInt(`${whole}${padded}`);
  return minorUnits(sign === '-' ? -raw : raw);
}

export function minorUnitsToDecimalString(amount: MinorUnits, scale = 2): `${string}` {
  const isNegative = amount < 0n;
  const abs = isNegative ? -amount : amount;
  const divisor = 10n ** BigInt(scale);
  const whole = abs / divisor;
  const frac = (abs % divisor).toString().padStart(scale, '0');
  return `${isNegative ? '-' : ''}${whole.toString()}.${frac}`;
}

export function formatMoney(money: Money, locale: string): string {
  const decimal = minorUnitsToDecimalString(money.amount, money.scale);
  // Modern Intl.NumberFormat.format accepts exact decimal strings (ES2023+/modern browsers)
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency: money.currency,
  }).format(decimal as `${number}`);
}
```

> [!IMPORTANT]
> Never mix `number` percentages with `BigInt` directly (`amount * 0.15` fails at compile time). Express rates in integer **basis points** (`1500n` for `15.00%` divided by `10_000n`) with an explicit rounding rule (e.g., half-up or banker's half-even).
