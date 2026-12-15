# Project Setup

Standard setup for a new React SPA in this stack. For an existing project, follow what it already has.
Versions: use the latest stable major of each package at setup time, then keep the lockfile.

## Create

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
```

## Packages

```bash
# runtime
npm i react-router @tanstack/react-query axios zustand \
  react-hook-form zod @hookform/resolvers \
  clsx tailwind-merge class-variance-authority lucide-react

# styling
npm i -D tailwindcss @tailwindcss/vite prettier prettier-plugin-tailwindcss

# test
npm i -D vitest jsdom @testing-library/react @testing-library/user-event \
  @testing-library/jest-dom msw

# lint: install ESLint explicitly (newer create-vite templates ship oxlint instead).
# typescript-eslint supports a limited TypeScript range: pin TypeScript to a version it supports (e.g. ~5.9).
npm i -D eslint @eslint/js typescript-eslint globals typescript@~5.9 \
  eslint-plugin-react-hooks eslint-plugin-react-refresh \
  eslint-config-prettier eslint-plugin-simple-import-sort @tanstack/eslint-plugin-query
# remove oxlint and its config if the template added them

# dev only
npm i -D @tanstack/react-query-devtools
```

| Concern | Package |
| :--- | :--- |
| Routing | `react-router` |
| Server state | `@tanstack/react-query` |
| HTTP | `axios` (through `httpClient` only) |
| Client state | `zustand` |
| Forms | `react-hook-form` + `zod` + `@hookform/resolvers` |
| Styling | `tailwindcss` v4 + `clsx` + `tailwind-merge` + `class-variance-authority` |
| Icons | `lucide-react` |
| Test | `vitest` + `@testing-library/*` + `msw` |

## package.json scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc -b --noEmit",
    "lint": "eslint .",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "test": "vitest",
    "test:run": "vitest run",
    "verify": "npm run typecheck && npm run lint && npm run format:check && npm run test:run && npm run build"
  }
}
```

`npm run verify` is the done-check for every task.

## vite.config.ts

```ts
import { fileURLToPath, URL } from 'node:url';

import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import { defineConfig } from 'vitest/config';

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
  },
  server: {
    port: 5173,
    // Same-origin /api in dev, so session cookies work without CORS setup.
    proxy: {
      '/api': { target: 'http://localhost:8080', changeOrigin: true },
    },
  },
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    css: false,
  },
});
```

## tsconfig.app.json (additions to the template)

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

## ESLint (additions to the template's `eslint.config.js`)

Base config (typescript-eslint, react-hooks, react-refresh; write it if the template did not) plus:

```js
import pluginQuery from '@tanstack/eslint-plugin-query';
import eslintConfigPrettier from 'eslint-config-prettier';
import simpleImportSort from 'eslint-plugin-simple-import-sort';

// inside the exported config array:
...pluginQuery.configs['flat/recommended'],
{
  files: ['**/*.{ts,tsx}'],
  plugins: { 'simple-import-sort': simpleImportSort },
  rules: {
    'simple-import-sort/imports': 'error',
    'simple-import-sort/exports': 'error',
    '@typescript-eslint/no-explicit-any': 'error',
    '@typescript-eslint/no-non-null-assertion': 'error',
    '@typescript-eslint/consistent-type-imports': 'error',
    'no-console': ['error', { allow: ['warn', 'error'] }],
    'no-debugger': 'error',
    'no-nested-ternary': 'error',
    eqeqeq: ['error', 'always'],
    curly: ['error', 'all'],
    'max-depth': ['error', 2],
    'max-params': ['error', 3],
  },
},
eslintConfigPrettier, // last: turns off rules that conflict with Prettier
```

## .prettierrc.json

```json
{
  "printWidth": 100,
  "singleQuote": true,
  "semi": true,
  "trailingComma": "all",
  "tabWidth": 2,
  "plugins": ["prettier-plugin-tailwindcss"],
  "tailwindStylesheet": "./src/index.css"
}
```

Add `.editorconfig` with `end_of_line = lf`, `charset = utf-8`, `indent_style = space`, `indent_size = 2`.

## src/index.css

```css
@import 'tailwindcss';

/* Design tokens. If the project has DESIGN.md, copy its tokens here. */
@theme {
  --color-canvas: #ffffff;
  --color-surface: #ffffff;
  --color-ink: #0f172a;
  --color-mute: #475569;
  --color-border: #e2e8f0;
  --color-primary: #2563eb;
  --color-on-primary: #ffffff;
  --color-danger: #dc2626;
  --color-success: #16a34a;
}
```

Components use token classes (`bg-primary`, `text-ink`), never raw palette classes (`bg-blue-600`).

## Test setup

```ts
// src/test/msw-server.ts
import { setupServer } from 'msw/node';

export const server = setupServer();
```

```ts
// src/test/setup.ts
import '@testing-library/jest-dom/vitest';

import { cleanup } from '@testing-library/react';
import { afterAll, afterEach, beforeAll } from 'vitest';

import { server } from './msw-server';

// MSW v3 renamed onUnhandledRequest to onUnhandledFrame (v2: onUnhandledRequest)
beforeAll(() => server.listen({ onUnhandledFrame: 'error' }));
afterEach(() => {
  server.resetHandlers();
  cleanup();
});
afterAll(() => server.close());
```

`renderWithProviders` is in `testing-examples.md`.

## Env

```bash
# .env.example (commit this)
VITE_API_BASE_URL=
```

Empty base URL means same-origin `/api` (dev proxy, prod reverse proxy). Add `.env.local` and `.env.*.local` to `.gitignore`.

## App entry

```tsx
// src/app/App.tsx
import { QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { RouterProvider } from 'react-router';

import { queryClient } from '@/global/api/query-client';
import { ConfirmDialog } from '@/global/components/layout/ConfirmDialog';
import { ToastViewport } from '@/global/components/layout/ToastViewport';

import { router } from './router';

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
      <ToastViewport />
      <ConfirmDialog />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

Lazy page declarations live in their own file: a file that exports `router` and also declares components
fails `react-refresh/only-export-components`.

```tsx
// src/app/lazy-pages.ts
import { lazy } from 'react';

export const LessonListPage = lazy(() =>
  import('@/pages/LessonListPage').then((m) => ({ default: m.LessonListPage })),
);
export const LoginPage = lazy(() =>
  import('@/pages/LoginPage').then((m) => ({ default: m.LoginPage })),
);
```

```tsx
// src/app/router.tsx
import { createBrowserRouter } from 'react-router';

import { RequireAuth } from '@/global/auth/RequireAuth';
import { AppLayout } from '@/global/components/layout/AppLayout';
import { RouteErrorPage } from '@/global/components/layout/RouteErrorPage';

import { LessonListPage, LoginPage } from './lazy-pages';

export const router = createBrowserRouter([
  { path: '/login', element: <LoginPage /> },
  {
    element: (
      <RequireAuth>
        <AppLayout />
      </RequireAuth>
    ),
    errorElement: <RouteErrorPage />,
    children: [{ path: '/', element: <LessonListPage /> }],
  },
]);
```

`AppLayout` renders `<Suspense fallback={<PageSkeleton />}><Outlet /></Suspense>`.

## Deployment (static)

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
```

```nginx
server {
  listen 8080;
  root /usr/share/nginx/html;

  add_header X-Content-Type-Options nosniff always;
  add_header Referrer-Policy strict-origin-when-cross-origin always;
  add_header Content-Security-Policy "frame-ancestors 'none'" always;

  location /api/ {
    proxy_pass http://backend:8080;
  }

  location / {
    try_files $uri /index.html;
  }
}
```

`.dockerignore`: `node_modules`, `dist`, `.git`, `.env*`, `coverage`.
