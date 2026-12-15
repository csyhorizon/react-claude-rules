---
paths:
  - "**/*.ts"
  - "**/*.tsx"
---

# TypeScript Style and Type Design

Formatting is owned by Prettier and ESLint (`project-setup.md`). Do not fight their output; run them instead.
These rules cover what the tools cannot enforce. When editing an existing file, match that file's style.

## Modules

- Named exports only. `export default` only where a tool requires it (e.g. `vite.config.ts`).
- `import type { ... }` for type-only imports (`verbatimModuleSyntax`).
- Import order: external packages → `@/global/*` → `@/{domain}/*` → relative. ESLint sorts them.
- Use the `@/` alias for anything outside the current folder. No `../../../`.
- No barrel `index.ts` that re-exports a whole folder. Import from the file.

## Control flow

- Nesting depth ≤ 2 for `if`/`for`/`switch`/`try`. Flatten with guard clauses or extract a function.
- Braces on every `if`/`else`/`for`/`while`, even for one line.
- No nested ternaries, in code or JSX. Use early returns or a small sub-component.
- `===` and `!==` only.
- Functions with more than 3 parameters take one object parameter.

## Naming

- Types, interfaces, components: `PascalCase` nouns. No `I` prefix, no `Type` suffix.
- Functions, variables: `camelCase`. Functions start with a verb. Booleans read as questions (`isOpen`, `hasNext`).
- Module constants: `UPPER_SNAKE_CASE` (`DEFAULT_PAGE_SIZE`).
- Acronyms are words: `httpClient`, `userId`, `parseJson`, `ApiResponse`.
- Full English words. No invented abbreviations.

## Comments

- Explain *why* (policy, browser quirk, backend constraint), never *what*.
- TSDoc `/** ... */` on exported hooks, services, and utils. No types inside TSDoc (`@param {string}` is wrong).
- `// ` on its own line above the code. No commented-out code. TODO format: `// TODO(owner or issue): task`.

## Types

- No `any`. Use `unknown` and narrow with a type guard.
- No non-null assertion `!`. No `as` casts except `as const` and narrowing a DOM event target.
- Model exclusive states as discriminated unions, not optional flags:
  `type State = { status: 'idle' } | { status: 'error'; error: AppError }`.
- Fixed value sets are literal unions or `as const` objects. Never TypeScript `enum`.
- `readonly` on props, DTO fields, and array parameters (`readonly Lesson[]`). Copy before sorting (`toSorted`).
- Let local variables infer. Write explicit return types on exported functions and hooks.
- Accept the narrowest input (`Pick<Lesson, 'lessonId'>`), return a complete type.
- Validate untrusted data at the boundary (form input, URL params, `localStorage`) with Zod. Trust typed API responses.

## Async

- `async`/`await`, no `.then` chains.
- Independent requests run in parallel (`Promise.all` or parallel queries). Never `await` them one by one.
- Never leave a promise floating. Handle it or mark it with `void` on purpose.
