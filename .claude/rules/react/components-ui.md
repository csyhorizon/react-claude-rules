---
paths:
  - "**/*.tsx"
  - "**/*.css"
---

# Components, UI, and Tailwind

Examples: `.claude/docs/react/component-examples.md`
If the project has `DESIGN.md`, its colors, type scale, radius, and component specs win over anything here.

## Component design

- One component, one job. Split at ~150 lines or when a second responsibility appears.
- Layers: tokens (`@theme` in CSS) → `global/components/ui` primitives → `global/components/layout` → `{domain}/components`.
  Lower layers never import higher ones. UI primitives never know domain words.
- Variants are literal unions via `cva` (`variant: 'primary' | 'secondary'`), not boolean props (`isPrimary`, `isLarge`).
- More than ~6 config props for layout parts → composition (`children`, slots like `footer?: ReactNode`).
- Presentational components take data and callbacks as props. Data fetching lives in hooks.

## State and effects

- Keep state in the smallest component that uses it. Move fast-changing state (input text, open/close) down.
- Derived values are computed during render. Never `useState` + `useEffect` to mirror props or other state.
- Event responses (submit, click) run in the event handler. Never set a flag and react to it in `useEffect`.
- `useEffect` only to sync with something outside React (subscriptions, DOM APIs, timers). Always clean up.
- No `useMemo`/`useCallback`/`memo` by default. Add only for a measured problem or a stable dependency need.
- `key` is a stable ID from data. Never the array index for lists that reorder or change.

## Rendering states

- Handle states with early returns at the top: loading → error → empty → content.
- Loading: `Skeleton` with the same size as the content. No bare spinner that collapses the layout.
- Empty: `EmptyState` with a message and a next action.
- Errors: route-level error boundary for render errors; toast or inline message for action errors.
- Submit buttons are disabled while the mutation is pending (`isPending`) to block double submits.

## Tailwind

- Combine classes with `cn()`. Never build class strings with template literals.
- Variants with `cva`. No `@apply` component classes; the reusable unit is the component.
- Tailwind scale and theme tokens only. No arbitrary values (`w-[137px]`, `#3B2A1A` inline) unless a token cannot express it.
- Mobile first: base classes for mobile, then `sm:` / `md:` / `lg:`.
- No inline `style={{}}` except for truly dynamic values (e.g. progress width percentage).

## Visual hierarchy

- Build hierarchy with weight and color contrast before size.
- One primary action per screen or dialog. Others are secondary or ghost.
- Destructive actions look calm until the confirmation dialog, where the confirm button uses the danger style.
- Separate areas with spacing and background contrast before borders.
- Long text: `max-w-prose`. Numbers that line up or change: `tabular-nums`.

## Accessibility

- Semantic elements first: `button` for actions, `a`/`Link` for navigation, real `label` for inputs.
- Never remove focus styles without a `focus-visible:` replacement.
- Icon-only buttons need `aria-label`.
- Form errors: `aria-invalid` and `aria-describedby` pointing to the error text.
- Toast container: `role="status"` + `aria-live="polite"`. Confirm dialog: `role="alertdialog"`, focus trap, `Escape` closes.
- Status is never shown by color alone; add text or an icon.
- Animations respect `prefers-reduced-motion` (`motion-safe:` / `motion-reduce:`).
- Touch targets at least 44×44 px.

## Assets

- Images have `width`/`height` or an aspect ratio to avoid layout shift. Decorative images use `alt=""`.
- Lazy-load heavy routes and widgets with `React.lazy` + `Suspense`.
- Import icons one by one (`import { Check } from 'lucide-react'`).
