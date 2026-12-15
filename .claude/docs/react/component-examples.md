# Component Examples

UI primitives for `global/components/ui` and feedback components for `global/components/layout`.
Colors use theme tokens from `src/index.css` (`bg-primary`, `text-ink`). Swap token values, not class names.

## Button (`global/components/ui/Button.tsx`)

```tsx
import { cva, type VariantProps } from 'class-variance-authority';
import type { ComponentProps } from 'react';

import { cn } from '@/global/utils/cn';

const buttonVariants = cva(
  'inline-flex items-center justify-center gap-2 font-semibold transition-colors ' +
    'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ink focus-visible:ring-offset-2 ' +
    'disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        primary: 'bg-primary text-on-primary hover:brightness-95',
        secondary: 'border border-border bg-surface text-ink hover:bg-canvas',
        ghost: 'text-ink hover:bg-canvas',
        danger: 'bg-danger text-white hover:brightness-95',
      },
      size: {
        md: 'min-h-11 rounded-xl px-5 text-base',
        lg: 'min-h-12 w-full rounded-xl px-6 text-base',
      },
    },
    defaultVariants: { variant: 'primary', size: 'md' },
  },
);

type ButtonProps = ComponentProps<'button'> & VariantProps<typeof buttonVariants>;

export function Button({ className, variant, size, type = 'button', ...props }: ButtonProps) {
  return <button type={type} className={cn(buttonVariants({ variant, size }), className)} {...props} />;
}
```

## Input (`global/components/ui/Input.tsx`)

```tsx
import type { ComponentProps } from 'react';

import { cn } from '@/global/utils/cn';

// React 19 passes `ref` as a normal prop, so React Hook Form's register() works without forwardRef.
export function Input({ className, ...props }: ComponentProps<'input'>) {
  return (
    <input
      className={cn(
        'min-h-11 w-full rounded-lg border border-border bg-surface px-4 text-base text-ink',
        'focus-visible:border-ink focus-visible:outline-none aria-invalid:border-danger',
        className,
      )}
      {...props}
    />
  );
}
```

## FormField (`global/components/ui/FormField.tsx`)

Connects label, hint, and error to the control. The control receives the ARIA props through a render function.

```tsx
import type { ReactNode } from 'react';

interface FieldProps {
  readonly id: string;
  readonly 'aria-invalid': boolean;
  readonly 'aria-describedby': string | undefined;
}

interface FormFieldProps {
  readonly id: string;
  readonly label: string;
  readonly hint?: string;
  readonly error?: string;
  readonly children: (field: FieldProps) => ReactNode;
}

export function FormField({ id, label, hint, error, children }: FormFieldProps) {
  const hintId = hint ? `${id}-hint` : undefined;
  const errorId = error ? `${id}-error` : undefined;
  const describedBy = [hintId, errorId].filter(Boolean).join(' ') || undefined;

  return (
    <div className="space-y-1.5">
      <label htmlFor={id} className="block text-sm font-semibold text-ink">
        {label}
      </label>
      {children({ id, 'aria-invalid': Boolean(error), 'aria-describedby': describedBy })}
      {hint && (
        <p id={hintId} className="text-sm text-mute">
          {hint}
        </p>
      )}
      {error && (
        <p id={errorId} role="alert" className="text-sm text-danger">
          {error}
        </p>
      )}
    </div>
  );
}
```

## Skeleton and EmptyState

```tsx
// global/components/ui/Skeleton.tsx
import type { ComponentProps } from 'react';

import { cn } from '@/global/utils/cn';

/** Size it like the content it replaces, so the layout does not shift. */
export function Skeleton({ className, ...props }: ComponentProps<'div'>) {
  return (
    <div aria-hidden="true" className={cn('animate-pulse rounded-lg bg-border', className)} {...props} />
  );
}

export function PageSkeleton() {
  return (
    <div role="status" aria-label="불러오는 중" className="space-y-4 p-4">
      <Skeleton className="h-8 w-1/2" />
      <Skeleton className="h-24 w-full" />
      <Skeleton className="h-24 w-full" />
    </div>
  );
}
```

```tsx
// global/components/ui/EmptyState.tsx
import type { ReactNode } from 'react';

interface EmptyStateProps {
  readonly title: string;
  readonly description?: string;
  readonly action?: ReactNode;
}

export function EmptyState({ title, description, action }: EmptyStateProps) {
  return (
    <div className="flex flex-col items-center gap-3 rounded-2xl bg-surface px-6 py-12 text-center">
      <p className="text-lg font-semibold text-ink">{title}</p>
      {description && <p className="max-w-prose text-sm text-mute">{description}</p>}
      {action}
    </div>
  );
}
```

## Rendering states with early returns

```tsx
export function LessonListView() {
  const { params, setPage } = useLessonSearchParams();
  const { data, status, error } = useLessonList(params);

  if (status === 'pending') {
    return <LessonListSkeleton />;
  }
  if (status === 'error') {
    return <ErrorMessage error={error} />;
  }
  if (data.content.length === 0) {
    return <EmptyState title="아직 레슨이 없어요" action={<Button>과목 고르기</Button>} />;
  }
  return <LessonList lessons={data.content} page={data.page} onPageChange={setPage} />;
}
```

## ConfirmDialog (`global/components/layout/ConfirmDialog.tsx`)

Replaces `window.confirm`. Uses native `<dialog>` for focus trap, `Escape`, and inert background.

```ts
// global/store/use-confirm-store.ts
import { create } from 'zustand';

export interface ConfirmOptions {
  readonly title: string;
  readonly description?: string;
  readonly confirmLabel?: string;
  readonly destructive?: boolean;
}

interface ConfirmState {
  readonly request: (ConfirmOptions & { readonly resolve: (ok: boolean) => void }) | null;
  readonly actions: {
    readonly close: (ok: boolean) => void;
  };
}

const useConfirmStore = create<ConfirmState>()((set, get) => ({
  request: null,
  actions: {
    close: (ok) => {
      get().request?.resolve(ok);
      set({ request: null });
    },
  },
}));

/** `if (await confirm({ title: '삭제할까요?', destructive: true })) { ... }` */
export function confirm(options: ConfirmOptions): Promise<boolean> {
  return new Promise((resolve) => {
    useConfirmStore.setState({ request: { ...options, resolve } });
  });
}

export const useConfirmRequest = (): ConfirmState['request'] => useConfirmStore((s) => s.request);
export const useConfirmActions = (): ConfirmState['actions'] => useConfirmStore((s) => s.actions);
```

```tsx
import { useEffect, useRef } from 'react';

import { Button } from '@/global/components/ui/Button';
import { useConfirmActions, useConfirmRequest } from '@/global/store/use-confirm-store';

/** Mount once in App. */
export function ConfirmDialog() {
  const request = useConfirmRequest();
  const { close } = useConfirmActions();
  const dialogRef = useRef<HTMLDialogElement>(null);

  // Sync the store with the native dialog's modal state.
  useEffect(() => {
    const dialog = dialogRef.current;
    if (request && dialog && !dialog.open) {
      dialog.showModal();
    }
  }, [request]);

  if (!request) {
    return null;
  }

  return (
    <dialog
      ref={dialogRef}
      role="alertdialog"
      aria-labelledby="confirm-title"
      aria-describedby={request.description ? 'confirm-description' : undefined}
      onCancel={() => close(false)}
      className="w-full max-w-sm rounded-2xl bg-surface p-6 backdrop:bg-ink/40"
    >
      <h2 id="confirm-title" className="text-lg font-bold text-ink">
        {request.title}
      </h2>
      {request.description && (
        <p id="confirm-description" className="mt-2 text-sm text-mute">
          {request.description}
        </p>
      )}
      <div className="mt-6 flex justify-end gap-2">
        <Button variant="secondary" onClick={() => close(false)}>
          취소
        </Button>
        <Button variant={request.destructive ? 'danger' : 'primary'} onClick={() => close(true)}>
          {request.confirmLabel ?? '확인'}
        </Button>
      </div>
    </dialog>
  );
}
```

The `confirm()` helper sets state from outside a component on purpose; it is the store's own public API.

## ToastViewport (`global/components/layout/ToastViewport.tsx`)

```tsx
import { X } from 'lucide-react';

import { useToastActions, useToasts } from '@/global/store/use-toast-store';
import { cn } from '@/global/utils/cn';

const VARIANT_CLASS = {
  success: 'border-success',
  error: 'border-danger',
  info: 'border-border',
} as const;

/** Mount once in App. */
export function ToastViewport() {
  const toasts = useToasts();
  const { dismiss } = useToastActions();

  return (
    <div
      role="status"
      aria-live="polite"
      className="fixed inset-x-0 bottom-4 z-50 mx-auto flex max-w-md flex-col gap-2 px-4"
    >
      {toasts.map((toast) => (
        <div
          key={toast.id}
          className={cn(
            'flex items-center justify-between rounded-xl border-l-4 bg-ink px-4 py-3 text-sm text-surface',
            VARIANT_CLASS[toast.variant],
          )}
        >
          <span>{toast.message}</span>
          <button type="button" aria-label="알림 닫기" onClick={() => dismiss(toast.id)}>
            <X className="size-4" aria-hidden="true" />
          </button>
        </div>
      ))}
    </div>
  );
}
```
