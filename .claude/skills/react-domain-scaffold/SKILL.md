---
name: react-domain-scaffold
description: Scaffold a React frontend domain (types, service, query hooks, components, page, route, tests) for a Spring REST API. Use when asked to add a new screen, domain, or CRUD UI.
argument-hint: "[domain-name] [short description]"
---

# React Domain Scaffold

Target: `$ARGUMENTS`

Rules in `.claude/rules/react/` apply throughout. This file is only the procedure.

## 1. Gather inputs

Get these, asking only for what is missing from the request:

- Domain name (lowercase singular, e.g. `lesson`) and a one-line purpose.
- Screens: list / detail / create / edit / custom (e.g. lesson player).
- The backend API: controller path, methods, request/response DTO fields. Read the Spring controller and DTOs if available.
- Whether the list is paged, and which filters go in the URL.

## 2. Inspect the project

Do not generate anything before this step. Read, don't assume:

- `package.json`: router, TanStack Query, Zustand, React Hook Form, Zod, MSW actually installed.
- `src/global/`: `httpClient`, `AppError`, `ApiResponse`, `PageResponse`, `queryClient`, `cn`, `Button`, `FormField`.
- An existing domain to mirror (folder layout, hook naming, test style).
- `src/app/router.tsx`: route shape, auth guard, lazy loading.
- `DESIGN.md`: tokens and components to use on these screens.

## 3. Confirm the plan

Show the user one short plan and wait for approval:

- Files to create (list) and the route paths.
- Decisions found in step 2, and open questions. Ask about every one that is unresolved:
  - Common base missing → create from `.claude/docs/react/common-base-signatures.md`?
  - Backend endpoint missing or its DTO unknown → wait for the backend, or define the contract now?
  - A needed package is not installed → add it?
  - Screen needs a UI component `DESIGN.md` does not define → closest existing component, or a new one?

## 4. Generate

In this order, so each layer compiles against the one before:

1. `{domain}/types/{domain}.types.ts`: DTOs matching the backend JSON field names exactly. Zod schema for forms.
2. `{domain}/services/{domain}-service.ts`: one function per endpoint, methods as the controller defines them.
3. `{domain}/hooks/{domain}-keys.ts` and `use-{domain}-queries.ts`: queries with `signal`, mutations that invalidate.
4. `{domain}/utils/`: pure logic the screens need (only if there is real logic).
5. `{domain}/components/`: view components with loading/error/empty states, then presentational pieces.
6. `pages/{Domain}*Page.tsx`: thin, one view each. Add lazy routes to `src/app/router.tsx`.
7. `{domain}/store/` only if client state is shared across components of the screen.

Examples: `.claude/docs/react/state-network-examples.md`, `component-examples.md`.

## 5. Tests

Follow the existing test style first; if none exists, use `.claude/docs/react/testing-examples.md`.

- `{domain}.fixture.ts` with `create{Domain}Fixture(overrides)`.
- Unit tests for every pure util.
- Component tests with MSW: success, empty, error, and each mutation's method + URI + body.

## 6. Verify

- `npm run verify` (typecheck, lint, format check, tests, build) passes.
- Report: files created, routes added, open questions left for the user.
