# Contract-First `openapi-typescript` & Zod v4 Boundary Validation

A resilient frontend never trusts network payloads, URL query strings, user input, or environment variables by assumption. Combine **compile-time contract generation** (`openapi-typescript`) with **runtime boundary validation** (**Zod v4**).

---

## 1. Contract-First API Layer (`openapi-typescript` + `openapi-fetch`)

Generate TypeScript definitions directly from the backend's OpenAPI 3.1 specification. Never hand-write API request/response DTOs that silently drift from server contracts.

### Package Scripts & CI Drift Gate

```json
{
  "scripts": {
    "api:generate": "openapi-typescript ./contracts/openapi.yaml -o ./src/shared/api/schema.generated.d.ts --immutable --empty-objects-unknown",
    "api:verify": "npm run api:generate && git diff --exit-code src/shared/api/schema.generated.d.ts"
  }
}
```

- `--immutable`: Generates `readonly` properties across all DTOs, enforcing React Compiler & TypeScript immutability.
- `--empty-objects-unknown`: Maps untyped `{}` OpenAPI objects to `Record<string, unknown>` instead of permissive `{}` / `any`.
- Commit `schema.generated.d.ts` (or generate deterministically in CI) and run `api:verify` in pull requests so contract changes are always visible in code review.

### Typed `openapi-fetch` Client with Middleware

```typescript
// src/shared/api/apiClient.ts
import createClient, { type Middleware } from 'openapi-fetch';
import type { paths } from './schema.generated';
import { env } from '../config/env';

const correlationMiddleware: Middleware = {
  async onRequest({ request }) {
    request.headers.set('X-Request-Id', crypto.randomUUID());
    return request;
  },
};

export const apiClient = createClient<paths>({
  baseUrl: env.VITE_API_BASE_URL,
  credentials: 'include', // Sends HttpOnly session cookies for BFF auth
});

apiClient.use(correlationMiddleware);
```

---

## 2. Zod v4 Idioms & Runtime Boundary Validation

Zod v4 introduces **tree-shakeable top-level string format schemas** and **standalone error formatting functions**. Always use Zod v4 APIs in new and refactored code:

| Legacy Zod v3 Pattern | Modern Zod v4 Standard |
| :--- | :--- |
| `z.string().email()` | `z.email()` |
| `z.string().uuid()` | `z.uuid()` *(RFC 4122/9562 strict; use `z.guid()` only for legacy non-RFC UUIDs)* |
| `z.string().url()` | `z.url()` |
| `z.string().datetime()` | `z.iso.datetime()` |
| `error.format()` | `z.treeifyError(error)` |
| `error.flatten()` | `z.flattenError(error)` |
| Custom error string joiner | `z.prettifyError(error)` |

### Validating API Boundaries & Transforming Decimal Strings to `BigInt`

Use Zod v4 at the boundary between untrusted JSON DTOs (typed by `openapi-typescript`) and strict domain models (branded `BigInt` minor units, `Date` / ISO timestamps):

```typescript
// src/features/billing/api/billingSchemas.ts
import { z } from 'zod';
import { parseDecimalToMinorUnits, type Money } from '../domain/money';

const decimalMoneyStringSchema = z
  .string()
  .regex(/^-?\d+(?:\.\d{1,2})?$/, 'Expected decimal string with up to 2 fractional digits');

export const invoiceDetailDtoSchema = z.object({
  id: z.uuid(),
  customerEmail: z.email(),
  status: z.enum(['DRAFT', 'ISSUED', 'PAID', 'VOIDED']),
  currency: z.enum(['BRL', 'USD', 'EUR']),
  totalDecimal: decimalMoneyStringSchema,
  issuedAt: z.iso.datetime(),
});

export interface InvoiceDetail {
  readonly id: string;
  readonly customerEmail: string;
  readonly status: 'DRAFT' | 'ISSUED' | 'PAID' | 'VOIDED';
  readonly total: Money;
  readonly issuedAt: string;
}

export function parseInvoiceDetail(raw: unknown): InvoiceDetail {
  const dto = invoiceDetailDtoSchema.parse(raw);
  return {
    id: dto.id,
    customerEmail: dto.customerEmail,
    status: dto.status,
    total: {
      amount: parseDecimalToMinorUnits(dto.totalDecimal, 2),
      currency: dto.currency,
      scale: 2,
    },
    issuedAt: dto.issuedAt,
  };
}
```

### Accessible Form Validation with `z.flattenError()`

```typescript
import { z } from 'zod';

export const createCustomerSchema = z.object({
  fullName: z.string().trim().min(2, 'Enter the customer full name').max(120),
  email: z.email('Enter a valid email address'),
  website: z.url('Enter a valid https:// URL').optional().or(z.literal('')),
});

export type CreateCustomerInput = z.infer<typeof createCustomerSchema>;

export function validateCreateCustomer(raw: unknown) {
  const result = createCustomerSchema.safeParse(raw);
  if (!result.success) {
    const flat = z.flattenError(result.error);
    return { ok: false as const, fieldErrors: flat.fieldErrors, formErrors: flat.formErrors };
  }
  return { ok: true as const, data: result.data };
}
```

---

## 3. Fail-Fast Environment Validation (`import.meta.env`)

Validate all public Vite runtime configuration once at startup with Zod v4 so misconfigured staging/production builds fail loudly and predictably rather than sending requests to `undefined/v1/...`:

```typescript
// src/shared/config/env.ts
import { z } from 'zod';

const envSchema = z.object({
  VITE_API_BASE_URL: z.url(),
  VITE_APP_ENV: z.enum(['development', 'staging', 'production']),
  VITE_SENTRY_DSN: z.url().optional(),
  VITE_FEATURE_NEW_CHECKOUT: z
    .enum(['true', 'false'])
    .default('false')
    .transform((v) => v === 'true'),
});

const parsed = envSchema.safeParse(import.meta.env);

if (!parsed.success) {
  throw new Error(`Invalid public environment configuration:\n${z.prettifyError(parsed.error)}`);
}

export const env = Object.freeze(parsed.data);
```

> [!CAUTION]
> Never accept secret keys, private tokens, or signing credentials in `envSchema`. Every `VITE_*` value is statically inlined into the public JavaScript bundle shipped to browsers.
