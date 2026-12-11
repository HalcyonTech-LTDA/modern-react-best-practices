# ESLint v10 Flat Config, Prettier & CI Quality Gates

Static analysis catches type leaks, Rules of Hooks / React Compiler violations, accessibility mistakes, and architectural boundary drift before code ever reaches review.

---

## 1. ESLint v10 Flat Config (`eslint.config.js`)

ESLint v10 uses native Flat Config exclusively (`eslint.config.js` / `.mjs`). Always use `// @ts-check`, `defineConfig` from `eslint/config`, type-aware `typescript-eslint`, native flat config from `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y`, `eslint-plugin-react-refresh`, and `eslint-config-prettier` last:

```js
// @ts-check
import { defineConfig } from 'eslint/config';
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';
import reactRefresh from 'eslint-plugin-react-refresh';
import jsxA11y from 'eslint-plugin-jsx-a11y';
import prettier from 'eslint-config-prettier';

export default defineConfig([
  {
    ignores: [
      'dist/**',
      '.vitest/**',
      'playwright-report/**',
      'src/shared/api/schema.generated.d.ts',
    ],
  },

  js.configs.recommended,

  ...tseslint.configs.strictTypeChecked,
  ...tseslint.configs.stylisticTypeChecked,

  {
    files: ['**/*.{ts,tsx}'],
    languageOptions: {
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    plugins: {
      'react-hooks': reactHooks,
      'react-refresh': reactRefresh,
      'jsx-a11y': jsxA11y,
    },
    rules: {
      ...reactHooks.configs.flat.recommended.rules,
      ...jsxA11y.flatConfigs.strict.rules,

      // React Fast Refresh hygiene
      'react-refresh/only-export-components': ['error', { allowConstantExport: true }],

      // Strict TypeScript & ESM guardrails
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/consistent-type-imports': [
        'error',
        { prefer: 'type-imports', fixStyle: 'inline-type-imports' },
      ],
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/switch-exhaustiveness-check': 'error',

      // Ban unsafe runtime patterns & legacy APIs
      'no-console': ['error', { allow: ['warn', 'error'] }],
      'no-restricted-imports': [
        'error',
        {
          patterns: [
            {
              group: ['react-router-dom'],
              message: 'Import from "react-router" directly in React Router v7.',
            },
            {
              group: ['../features/*/*', '../../features/*/*'],
              message: 'Import only from a feature public entry point (features/<name>/index.ts).',
            },
          ],
        },
      ],
    },
  },

  // Relax specific rules inside test files where fixtures/mocks need flexibility
  {
    files: ['**/*.test.{ts,tsx}', 'e2e/**/*.ts'],
    rules: {
      '@typescript-eslint/no-non-null-assertion': 'off',
    },
  },

  // Always last: disables formatting rules that conflict with Prettier
  prettier,
]);
```

---

## 2. Prettier Configuration (`.prettierrc`)

Keep formatting 100% mechanical and conflict-free with ESLint and Tailwind CSS v4:

```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "endOfLine": "lf",
  "plugins": ["prettier-plugin-tailwindcss"],
  "tailwindStylesheet": "./src/styles/app.css"
}
```

- Setting `"tailwindStylesheet": "./src/styles/app.css"` tells `prettier-plugin-tailwindcss` to read your CSS-first `@theme` tokens directly from Tailwind v4 instead of looking for a legacy `tailwind.config.js`.

---

## 3. Ordered Fail-Fast CI Quality Gate Pipeline

Execute quality checks from fastest/cheapest to heaviest so pull requests get immediate signal:

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint": "eslint . --max-warnings=0",
    "format:check": "prettier --check .",
    "api:verify": "npm run api:generate && git diff --exit-code src/shared/api/schema.generated.d.ts",
    "test:ci": "vitest run --coverage",
    "build": "vite build",
    "e2e:ci": "playwright test",
    "verify:all": "npm run typecheck && npm run lint && npm run format:check && npm run api:verify && npm run test:ci && npm run build"
  }
}
```

### Non-Negotiable CI Gates

1. **Zero Type Errors**: `tsc --noEmit` under TypeScript 5.9+ `strict` + `noUncheckedIndexedAccess` + `erasableSyntaxOnly`.
2. **Zero Lint Warnings**: `eslint . --max-warnings=0` (warnings that never fail CI permanently rot).
3. **Zero Format Drift**: `prettier --check .`.
4. **Zero Contract Drift**: `api:verify` confirms `schema.generated.d.ts` matches the committed OpenAPI specification.
5. **Coverage Thresholds**: `vitest run --coverage` passes `@vitest/coverage-v8` thresholds with zero unhandled MSW requests.
6. **Build & Bundle Budget**: `vite build` succeeds cleanly under Rolldown and passes compressed JS/CSS size budgets.
7. **Playwright E2E & WCAG 2.2 AA**: Critical flows and `@axe-core/playwright` `wcag22aa` assertions pass against `vite preview`.
