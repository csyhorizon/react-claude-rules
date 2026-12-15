---
paths:
  - "**/*.ts"
  - "**/*.tsx"
---

# Testing, Changing Existing Code, and Refactoring

Examples: `.claude/docs/react/testing-examples.md`

## What to test

| Code | Test |
| :--- | :--- |
| Pure utils (scoring, validation, formatting) | Vitest unit tests, thoroughly |
| Hooks with queries/mutations | Component test through the UI, or `renderHook` + MSW |
| Domain components | React Testing Library + MSW, key user scenarios |
| Trivial markup, UI primitives without logic | No test |

- Test observable behavior: what the user sees and can do. Never internal state, hook calls, or props passed to children.
- A component mixing fetching, calculation, and markup → split (humble view): pure util + hook + thin view.
  Apply this to code you are writing or were asked to change; for other code, point it out.

## How

- Query by role, label, text: `getByRole('button', { name: '확인' })`. No CSS selectors or `data-testid` unless nothing else works.
- `userEvent` (with `await`), not `fireEvent`.
- Network: MSW handlers returning real `ApiResponse<T>` JSON. Never mock `axios` or `httpClient` internals.
- Each test gets a fresh `QueryClient` with `retry: false` (`renderWithProviders`).
- Fix time with `vi.setSystemTime` or a `now` parameter. No `new Date()` inside pure utils without a parameter.
- Mark `// Given`, `// When`, `// Then`. One behavior per test.
- No `if`/`for` in tests. Use `it.each` for input tables.
- Build data with `create{Domain}Fixture(overrides)`. No shared mutable fixtures in `beforeEach`.
- Test names describe the scenario in plain language (`it('shows the correct answer after a wrong choice')`).
- MSW `onUnhandledRequest: 'error'` so missing handlers fail loudly.

## Required cases for a domain screen

- Loading shows a skeleton; empty data shows `EmptyState`; an `AppError` shows the error feedback.
- Create/update/delete send the right method and URI, and the list refreshes after success.
- Submit is disabled while pending.

## Changing existing code

- Find where to test → add a characterization test that pins current behavior → change.
- Do not change existing visible behavior until confirmed whether it is a bug or intended.
- Never add a feature and refactor in the same step. Refactoring keeps all tests green.

## Refactoring

Apply only to code you are already changing, or when asked.

- `useEffect` that mirrors state → compute during render.
- Flag + `useEffect` reacting to a click → move the logic into the handler.
- Nested conditional JSX → early returns or sub-components.
- Complex condition → named function (`canRetryLesson(progress)`).
- Repeated `switch` on a type → lookup object or variant map.
- Long component → extract hook, sub-components, pure utils.
- More than 3 parameters → one object parameter.
- Prop drilling through 3+ levels → composition first, then a domain store.
