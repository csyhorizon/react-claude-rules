# GEMINI.md

Gemini CLI entry point for the React frontend rules. The rules are shared with Claude Code and live in `.claude/`.
Gemini CLI does not load `.claude/rules/` by itself and has no per-path loading, so the rules are imported here.
Ignore the `paths:` frontmatter at the top of each imported file; it is for Claude Code.

## Always-on rules

@./.claude/rules/react/00-overview.md
@./.claude/rules/react/typescript-style.md
@./.claude/rules/react/components-ui.md
@./.claude/rules/react/state-network.md
@./.claude/rules/react/testing-refactoring.md
@./.claude/rules/react/security.md

## On-demand references

Do not load these up front. Read the file when the task needs it:

| Task | Read |
| :--- | :--- |
| New project, config, scripts, Docker | `.claude/docs/react/project-setup.md` |
| `httpClient`, `AppError`, API types, `queryClient`, auth, `cn`, toast | `.claude/docs/react/common-base-signatures.md` |
| Domain service, query hooks, URL state, Zustand store, form | `.claude/docs/react/state-network-examples.md` |
| UI primitives, `FormField`, `ConfirmDialog`, toast viewport | `.claude/docs/react/component-examples.md` |
| Tests, fixtures, MSW | `.claude/docs/react/testing-examples.md` |

## New domain or screen

Follow `.claude/skills/react-domain-scaffold/SKILL.md` step by step. `$ARGUMENTS` there means the user's request.

## Done check

Run `npm run verify` before reporting a task as done.
