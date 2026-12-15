# Common Base Signatures

Standard modules for `src/global/`. Create them only if the project has none and the user approved.
If the project already has equivalents, use those instead. They match the Spring `common-base-signatures.md`.

## API types (`global/types/api.types.ts`)

```ts
/** Wrapper for every backend response (Spring `ApiResponse<T>`). */
export interface ApiResponse<T> {
  readonly success: boolean;
  readonly code: string;
  readonly message: string;
  readonly data: T;
  readonly timestamp: string;
}

/** Spring `Page<T>` serialized with `pageSerializationMode = VIA_DTO`. Page numbers are 0-based. */
export interface PageResponse<T> {
  readonly content: readonly T[];
  readonly page: {
    readonly size: number;
    readonly number: number;
    readonly totalElements: number;
    readonly totalPages: number;
  };
}

/** Spring `Pageable` query parameters. `sort` is `field,asc` or `field,desc`. */
export interface PageRequest {
  readonly page?: number;
  readonly size?: number;
  readonly sort?: string;
}
```

## AppError (`global/error/app-error.ts`)

```ts
/** Backend `ErrorCode` codes plus client-only codes. */
export const ERROR_CODES = {
  INVALID_INPUT_VALUE: 'C001',
  INTERNAL_SERVER_ERROR: 'C002',
  UNAUTHORIZED_ACCESS: 'A001',
  FORBIDDEN_ACCESS: 'A002',
  RESOURCE_NOT_FOUND: 'D001',
  DUPLICATE_RESOURCE: 'D002',
  CONCURRENT_MODIFICATION: 'D003',
  EXTERNAL_API_COMMUNICATION_ERROR: 'E001',
  NETWORK_ERROR: 'NETWORK_ERROR',
  REQUEST_CANCELED: 'REQUEST_CANCELED',
} as const;

export type ErrorCode = (typeof ERROR_CODES)[keyof typeof ERROR_CODES];

export interface AppErrorOptions {
  readonly code: ErrorCode | (string & {});
  readonly message: string;
  readonly httpStatus: number;
  readonly cause?: unknown;
}

/** The only error type UI code handles. Takes one options object (max-params: 3). */
export class AppError extends Error {
  readonly code: ErrorCode | (string & {});
  readonly httpStatus: number;

  constructor({ code, message, httpStatus, cause }: AppErrorOptions) {
    super(message, { cause });
    this.name = 'AppError';
    this.code = code;
    this.httpStatus = httpStatus;
  }

  get isCanceled(): boolean {
    return this.code === ERROR_CODES.REQUEST_CANCELED;
  }
}

export function isAppError(error: unknown): error is AppError {
  return error instanceof AppError;
}
```

## httpClient (`global/api/http-client.ts`)

```ts
import axios, { type AxiosError, type AxiosRequestConfig } from 'axios';

import { AppError, ERROR_CODES } from '@/global/error/app-error';
import type { ApiResponse } from '@/global/types/api.types';

const API_TIMEOUT_MS = 10_000;
const NETWORK_ERROR_MESSAGE = '네트워크 오류가 발생했습니다. 잠시 후 다시 시도해 주세요.';

const instance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL ?? '',
  timeout: API_TIMEOUT_MS,
  withCredentials: true,
});

instance.interceptors.response.use(
  (response) => response,
  (error: AxiosError<Partial<ApiResponse<null>>>) => {
    if (axios.isCancel(error)) {
      return Promise.reject(new AppError({ code: ERROR_CODES.REQUEST_CANCELED, message: '', httpStatus: 0, cause: error }));
    }
    const status = error.response?.status ?? 0;
    const body = error.response?.data;
    const code = body?.code ?? ERROR_CODES.NETWORK_ERROR;
    const message = body?.message ?? NETWORK_ERROR_MESSAGE;
    return Promise.reject(new AppError({ code, message, httpStatus: status, cause: error }));
  },
);

function unwrap<T>(body: ApiResponse<T>, status: number): T {
  if (!body.success) {
    throw new AppError({ code: body.code, message: body.message, httpStatus: status });
  }
  return body.data;
}

/** Project HTTP client. Returns the unwrapped `data`; throws `AppError` on failure. */
export const httpClient = {
  async get<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await instance.get<ApiResponse<T>>(url, config);
    return unwrap(response.data, response.status);
  },
  async post<T>(url: string, body?: unknown, config?: AxiosRequestConfig): Promise<T> {
    const response = await instance.post<ApiResponse<T>>(url, body, config);
    return unwrap(response.data, response.status);
  },
  async put<T>(url: string, body?: unknown, config?: AxiosRequestConfig): Promise<T> {
    const response = await instance.put<ApiResponse<T>>(url, body, config);
    return unwrap(response.data, response.status);
  },
  async patch<T>(url: string, body?: unknown, config?: AxiosRequestConfig): Promise<T> {
    const response = await instance.patch<ApiResponse<T>>(url, body, config);
    return unwrap(response.data, response.status);
  },
  async delete<T = void>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await instance.delete<ApiResponse<T>>(url, config);
    return unwrap(response.data, response.status);
  },
  /** multipart/form-data upload. Axios sets the boundary header from `FormData`. */
  async postMultipart<T>(url: string, formData: FormData, config?: AxiosRequestConfig): Promise<T> {
    const response = await instance.post<ApiResponse<T>>(url, formData, config);
    return unwrap(response.data, response.status);
  },
} as const;
```

For a JSON part next to files (Spring `@RequestPart`):
`formData.append('request', new Blob([JSON.stringify(dto)], { type: 'application/json' }))`.

## queryClient (`global/api/query-client.ts`)

```ts
import { MutationCache, QueryCache, QueryClient } from '@tanstack/react-query';

import { authKeys } from '@/global/auth/auth-keys';
import { ERROR_CODES, isAppError } from '@/global/error/app-error';
import { toast } from '@/global/store/use-toast-store';

const MAX_RETRY = 2;

function shouldRetry(failureCount: number, error: unknown): boolean {
  if (isAppError(error) && error.httpStatus >= 400 && error.httpStatus < 500) {
    return false;
  }
  return failureCount < MAX_RETRY;
}

function handleUnauthorized(error: unknown): boolean {
  if (!isAppError(error) || error.code !== ERROR_CODES.UNAUTHORIZED_ACCESS) {
    return false;
  }
  // RequireAuth sees the null user and redirects to /login.
  queryClient.setQueryData(authKeys.me(), null);
  return true;
}

export const queryClient: QueryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error) => {
      handleUnauthorized(error);
    },
  }),
  mutationCache: new MutationCache({
    onError: (error) => {
      if (handleUnauthorized(error) || !isAppError(error) || error.isCanceled) {
        return;
      }
      // C001 is shown next to form fields by the form itself.
      if (error.code !== ERROR_CODES.INVALID_INPUT_VALUE) {
        toast.error(error.message);
      }
    },
  }),
  defaultOptions: {
    queries: { staleTime: 30_000, retry: shouldRetry, refetchOnWindowFocus: false },
    mutations: { retry: false },
  },
});
```

## Current user (`global/auth/`)

The current user is server state: read it with a query, never copy it into a store.

```ts
// global/auth/auth.types.ts
export type UserRole = 'ADMIN' | 'USER';

export interface CurrentUser {
  readonly userId: string;
  readonly role: UserRole;
  readonly displayName?: string;
}
```

```ts
// global/auth/auth-keys.ts
export const authKeys = {
  all: ['auth'] as const,
  me: () => [...authKeys.all, 'me'] as const,
};
```

```ts
// global/auth/use-current-user.ts
import { useQuery } from '@tanstack/react-query';

import { httpClient } from '@/global/api/http-client';
import { ERROR_CODES, isAppError } from '@/global/error/app-error';

import { authKeys } from './auth-keys';
import type { CurrentUser } from './auth.types';

async function fetchCurrentUser(signal: AbortSignal): Promise<CurrentUser | null> {
  try {
    return await httpClient.get<CurrentUser>('/api/auth/me', { signal });
  } catch (error) {
    if (isAppError(error) && error.code === ERROR_CODES.UNAUTHORIZED_ACCESS) {
      return null;
    }
    throw error;
  }
}

/** `undefined` while loading, `null` when signed out. */
export function useCurrentUser(): { user: CurrentUser | null | undefined; isLoading: boolean } {
  const query = useQuery({
    queryKey: authKeys.me(),
    queryFn: ({ signal }) => fetchCurrentUser(signal),
    staleTime: Infinity,
  });
  return { user: query.data, isLoading: query.isPending };
}
```

```tsx
// global/auth/RequireAuth.tsx
import type { ReactNode } from 'react';
import { Navigate, useLocation } from 'react-router';

import { PageSkeleton } from '@/global/components/ui/Skeleton';

import { useCurrentUser } from './use-current-user';

export function RequireAuth({ children }: { readonly children: ReactNode }) {
  const { user, isLoading } = useCurrentUser();
  const location = useLocation();

  if (isLoading) {
    return <PageSkeleton />;
  }
  if (!user) {
    const redirect = encodeURIComponent(location.pathname + location.search);
    return <Navigate to={`/login?redirect=${redirect}`} replace />;
  }
  return children;
}
```

```ts
// global/auth/safe-redirect.ts
/** Allows only internal paths, to block open redirects. */
export function toSafeRedirect(value: string | null): string {
  if (!value || !value.startsWith('/') || value.startsWith('//')) {
    return '/';
  }
  return value;
}
```

## cn and formatters (`global/utils/`)

```ts
// global/utils/cn.ts
import { type ClassValue, clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}
```

If `@theme` defines custom tokens that clash with Tailwind names (e.g. a `text-*` color and a `text-*` size),
configure them with `extendTailwindMerge`.

```ts
// global/utils/format.ts
const NUMBER_FORMAT = new Intl.NumberFormat('ko-KR');
const DATE_FORMAT = new Intl.DateTimeFormat('sv-SE', {
  timeZone: 'Asia/Seoul',
  year: 'numeric',
  month: '2-digit',
  day: '2-digit',
});
const DATE_TIME_FORMAT = new Intl.DateTimeFormat('sv-SE', {
  timeZone: 'Asia/Seoul',
  year: 'numeric',
  month: '2-digit',
  day: '2-digit',
  hour: '2-digit',
  minute: '2-digit',
  hour12: false,
});

export function formatNumber(value: number): string {
  return NUMBER_FORMAT.format(value);
}

/** ISO string → `YYYY-MM-DD` in Asia/Seoul. Invalid or empty → `-`. */
export function formatDate(iso: string | null | undefined): string {
  return formatWith(DATE_FORMAT, iso);
}

/** ISO string → `YYYY-MM-DD HH:mm` in Asia/Seoul. Invalid or empty → `-`. */
export function formatDateTime(iso: string | null | undefined): string {
  return formatWith(DATE_TIME_FORMAT, iso);
}

function formatWith(format: Intl.DateTimeFormat, iso: string | null | undefined): string {
  if (!iso) {
    return '-';
  }
  const date = new Date(iso);
  return Number.isNaN(date.getTime()) ? '-' : format.format(date);
}
```

## Toast store (`global/store/use-toast-store.ts`)

```ts
import { create } from 'zustand';

export type ToastVariant = 'success' | 'error' | 'info';

export interface Toast {
  readonly id: string;
  readonly variant: ToastVariant;
  readonly message: string;
}

interface ToastState {
  readonly toasts: readonly Toast[];
  readonly actions: {
    readonly show: (variant: ToastVariant, message: string) => void;
    readonly dismiss: (id: string) => void;
  };
}

const TOAST_DURATION_MS = 3_500;

const useToastStore = create<ToastState>()((set) => ({
  toasts: [],
  actions: {
    show: (variant, message) => {
      const id = crypto.randomUUID();
      set((state) => ({ toasts: [...state.toasts, { id, variant, message }] }));
      setTimeout(() => {
        set((state) => ({ toasts: state.toasts.filter((t) => t.id !== id) }));
      }, TOAST_DURATION_MS);
    },
    dismiss: (id) => {
      set((state) => ({ toasts: state.toasts.filter((t) => t.id !== id) }));
    },
  },
}));

export const useToasts = (): readonly Toast[] => useToastStore((state) => state.toasts);
export const useToastActions = (): ToastState['actions'] => useToastStore((state) => state.actions);

/** For code outside components (query/mutation callbacks). */
export const toast = {
  success: (message: string): void => useToastStore.getState().actions.show('success', message),
  error: (message: string): void => useToastStore.getState().actions.show('error', message),
  info: (message: string): void => useToastStore.getState().actions.show('info', message),
};
```

`ConfirmDialog` and its store are in `component-examples.md`.
