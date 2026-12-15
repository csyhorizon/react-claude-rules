---
paths:
  - "src/**/services/**"
  - "src/**/hooks/**"
  - "src/**/store/**"
  - "src/global/api/**"
  - "src/**/*.types.ts"
  - "src/**/components/**/*Form*.tsx"
---

# State, Network, and Forms

Examples: `.claude/docs/react/state-network-examples.md`, `.claude/docs/react/common-base-signatures.md`

## Where state lives

| Kind | Example | Tool |
| :--- | :--- | :--- |
| Server data | lesson list, user profile | TanStack Query |
| URL state | page, filter, selected tab | `useSearchParams` |
| Local UI | dropdown open, input draft | `useState` / `useReducer` |
| Shared client UI | lesson player progress, multi-step wizard | Zustand domain store |
| Current user | signed-in user and role | `useCurrentUser()` query in `global/auth` |
| Global app UI | toasts, confirm dialog | Zustand in `global/store` |
| Form | field values, validation | React Hook Form + Zod |

- Never copy server data into Zustand or `useState`. Read it from the query; invalidate to refresh.
- State that must survive refresh or sharing a link goes in the URL.

## Network

- All calls go through `httpClient` (`global/api/http-client.ts`). Never `axios` or `fetch` directly.
- `httpClient` methods: `get`, `post`, `put`, `patch`, `delete`. Use the one the backend controller defines.
- Base URL comes from `import.meta.env.VITE_API_BASE_URL`. In dev, Vite proxies `/api` to the backend.
- Cookies: `withCredentials: true`. Never read or write auth cookies from JavaScript.
- Each domain has `{domain}-service.ts` with typed functions (`getLessons(params, signal)`). Services hold no state.
- Pass the query `signal` into GET calls so TanStack Query can cancel stale requests.
- File upload: `FormData` + `httpClient.postMultipart`. Check type and size on the client before sending.

## Errors

- The response interceptor turns every failure into `AppError { code, message, httpStatus }`.
- UI and hooks never read Axios internals (`error.response?.data`). Use `isAppError(error)`.
- `401 A001`: clear the current user and go to login (handled once, in the global query/mutation error handler).
- `403 A002`: toast with the backend message.
- `400 C001`: show next to the form fields when possible, otherwise toast.
- Canceled requests are ignored silently.

## TanStack Query

- Query keys come from a per-domain key factory (`lessonKeys.list(params)`). No inline array literals.
- One hook per use case: `useLessonList(params)`, `useLesson(id)`, `useCreateLesson()`.
- Mutations invalidate the affected keys on success. Optimistic updates only when the UX needs them.
- `enabled` for dependent queries instead of conditional hook calls.
- Defaults live in `queryClient` (`staleTime`, `retry`). Do not repeat them per query without a reason.
- Retry only idempotent reads. Never retry `401`/`403`/`4xx`.

## Zustand

- Small stores by purpose. No single app-wide store.
- Subscribe with atomic selectors: `useStore((s) => s.currentIndex)`. Never `const { a, b } = useStore()`.
- A selector that returns a new object or array uses `useShallow`.
- Actions live under `actions` and are exposed through a hook (`useLessonPlayerActions()`).
- Change state only through store actions. Never `useStore.setState` from outside.
- Derived values come from selectors, not stored fields.
- `persist` middleware only for non-sensitive preferences. Never tokens or personal data.

## Forms

- React Hook Form + `zodResolver(schema)`. One Zod schema per form in `{domain}/types` or `{domain}/utils`.
- Infer the form type from the schema (`z.infer<typeof schema>`). Do not declare it twice.
- Validation runs on submit and on blur. No hand-written `if` chains in handlers.
- Map backend `C001` errors to `setError` on the matching field when the field is known.
- Disable submit while the mutation is pending.
