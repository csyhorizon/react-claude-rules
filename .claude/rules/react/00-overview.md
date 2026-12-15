---
paths:
  - "src/**/*.ts"
  - "src/**/*.tsx"
  - "package.json"
  - "vite.config.*"
  - "tsconfig*.json"
---

# React Frontend Rules: Core (React 19 / TypeScript 5 / Vite SPA)

Applies to all frontend code in this stack. `CLAUDE.md` takes precedence if anything here conflicts with it.
Topic rules live next to this file; code examples live in `.claude/docs/react/` (read only when the task needs them):

- `project-setup.md`: packages, `vite.config.ts`, `tsconfig`, ESLint, Prettier, Vitest/MSW setup
- `common-base-signatures.md`: `ApiResponse`, `PageResponse`, `AppError`, `httpClient`, `queryClient`, `cn`, toast store
- `state-network-examples.md`: domain service, query keys, TanStack Query hooks, Zustand store, form with Zod
- `component-examples.md`: `Button` (cva), `FormField`, `ConfirmDialog`, `EmptyState`, `Skeleton`
- `testing-examples.md`: fixtures, pure-function tests, RTL + MSW component tests

## Stack

Base stack (always):

- React 19, TypeScript 5 (`strict`, `noUncheckedIndexedAccess`), Vite.
- React Router (`react-router`) for routing.
- Axios through the single `httpClient` only.
- TanStack Query for server state. Zustand for shared client state.
- Tailwind CSS with `cn()` (`clsx` + `tailwind-merge`) and `cva`.
- React Hook Form + Zod for forms.
- Vitest + React Testing Library + MSW.
- ESLint + Prettier own formatting. Do not hand-format against them.

Never introduce a new library the project does not use without asking. Check `package.json` first.

## Directory structure

Domain-based, mirroring the Spring backend (`global/` + `{domain}/`). No `features/` or `domains/` wrapper folder.

```text
src/
├── app/                 # App.tsx, router.tsx, providers (QueryClientProvider, router)
├── pages/               # Thin route components: read params, render one domain view
├── global/
│   ├── api/             # httpClient, queryClient
│   ├── auth/            # useCurrentUser query, RequireAuth guard, safe redirect
│   ├── components/ui/   # Button, Input, Badge, Dialog, Skeleton, EmptyState (no domain terms)
│   ├── components/layout/
│   ├── error/           # AppError, ERROR_CODES
│   ├── hooks/
│   ├── store/           # toast, confirm dialog
│   ├── types/           # ApiResponse, PageResponse
│   └── utils/           # cn, format
└── {domain}/            # lowercase singular noun: lesson, question, user
    ├── components/
    ├── hooks/           # use{Domain}Query / use{Domain}Mutation
    ├── services/        # {domain}-service.ts: httpClient calls only
    ├── store/           # Zustand, only if state is shared across components
    ├── types/           # {domain}.types.ts: DTOs and domain types
    └── utils/           # pure logic: calculation, validation
```

Dependency direction: `pages` → `{domain}` → `global`. `global` never imports a domain.
A domain never imports another domain's internals; promote shared code to `global/`.

## Naming

| Role | File | Symbol |
| :--- | :--- | :--- |
| Component | `PascalCase.tsx` | `export function LessonCard` |
| Hook | `use-kebab-case.ts` | `useLessonList` |
| Service | `{domain}-service.ts` | `lessonService` |
| Store | `use-{name}-store.ts` | `useLessonPlayerStore` |
| Types | `{domain}.types.ts` | `Lesson`, `LessonCreateRequest`, `LessonResponse` |
| Pure utils | `{domain}-utils.ts`, `{domain}-validator.ts` | `calculateScore` |
| Test | `*.test.ts(x)` next to the file | |
| Fixture | `{domain}.fixture.ts` | `createLessonFixture(overrides)` |

Request/response type names match the backend DTO names (`*CreateRequest`, `*UpdateRequest`, `*SearchRequest`, `*Response`).
Field names match the backend JSON exactly. Do not rename them in the frontend.

## Backend contract (Spring)

- Every response is `ApiResponse<T>`: `{ success, code, message, data, timestamp }`. `httpClient` unwraps `data`.
- HTTP methods follow the backend controller. Default mapping:

| Action | Method | URI |
| :--- | :--- | :--- |
| List / search | `GET` | `/api/{plural}` |
| Detail | `GET` | `/api/{plural}/{id}` |
| Create | `POST` | `/api/{plural}` |
| Update | `PUT` | `/api/{plural}/{id}` |
| Delete | `DELETE` | `/api/{plural}/{id}` |

  Use `PATCH` only when the backend endpoint is `@PatchMapping`. Check the controller; do not guess.
- Paged lists use Spring `Page<T>` serialized as `PageResponse<T>` (`content` + `page`). Page numbers are 0-based.
- Error codes map from the backend `ErrorCode`: `C001` 400, `C002` 500, `A001` 401, `A002` 403, `D001` 404, `D002`/`D003` 409.
- Never send a user ID in a request body or query. The backend reads the current user from the session/token.

## Layer responsibilities

- `pages/`: route params, `<Suspense>`/error boundary, render one domain view. No fetching logic, no business branching.
- Domain components: layout and wiring user events to hooks. Presentational components take props and callbacks only.
- Hooks: TanStack Query calls, mutations, navigation and toasts after success or failure.
- Services: `httpClient` calls with typed request/response. No React, no UI.
- Utils: pure TypeScript. No React, no browser APIs, no `httpClient`.

## Common base

- Before writing a domain, check whether `httpClient`, `AppError`, `ApiResponse`, `PageResponse`, `queryClient`, `cn` exist.
- If they are missing, ask before creating them. If approved, use `common-base-signatures.md`; do not invent your own.

## Policies

- **Time**: show dates in `Asia/Seoul` through `global/utils/format.ts`. Never `toLocaleString()` without arguments.
- **Numbers**: format with `Intl.NumberFormat('ko-KR')`; use `tabular-nums` where numbers line up or change live.
- **Feedback**: no `alert`, `confirm`, `prompt`. Use the toast store and `ConfirmDialog`.
- **Logging**: no `console.log`, `debugger` in committed code. Never log tokens or personal data.
- **Design**: if the project has `DESIGN.md`, its tokens and component rules override every visual value in these rules.
