# State and Network Examples

One domain (`lesson`) end to end: types → service → query keys → hooks → store → form.
It talks to a Spring `LessonController` at `/api/lessons`.

## Types (`lesson/types/lesson.types.ts`)

```ts
import type { PageRequest } from '@/global/types/api.types';

export const LESSON_STATUSES = ['LOCKED', 'AVAILABLE', 'COMPLETED'] as const;
export type LessonStatus = (typeof LESSON_STATUSES)[number];

export interface LessonResponse {
  readonly lessonId: number;
  readonly title: string;
  readonly subjectCode: string;
  readonly status: LessonStatus;
  readonly questionCount: number;
}

export interface LessonSearchRequest extends PageRequest {
  readonly subjectCode?: string;
  readonly status?: LessonStatus;
}

export interface LessonCreateRequest {
  readonly title: string;
  readonly subjectCode: string;
}

export type LessonUpdateRequest = LessonCreateRequest;
```

## Service (`lesson/services/lesson-service.ts`)

```ts
import { httpClient } from '@/global/api/http-client';
import type { PageResponse } from '@/global/types/api.types';

import type {
  LessonCreateRequest,
  LessonResponse,
  LessonSearchRequest,
  LessonUpdateRequest,
} from '../types/lesson.types';

const BASE_URL = '/api/lessons';

export const lessonService = {
  getLessons(params: LessonSearchRequest, signal?: AbortSignal): Promise<PageResponse<LessonResponse>> {
    return httpClient.get(BASE_URL, { params, signal });
  },
  getLesson(lessonId: number, signal?: AbortSignal): Promise<LessonResponse> {
    return httpClient.get(`${BASE_URL}/${lessonId}`, { signal });
  },
  createLesson(request: LessonCreateRequest): Promise<LessonResponse> {
    return httpClient.post(BASE_URL, request);
  },
  updateLesson(lessonId: number, request: LessonUpdateRequest): Promise<LessonResponse> {
    return httpClient.put(`${BASE_URL}/${lessonId}`, request);
  },
  deleteLesson(lessonId: number): Promise<void> {
    return httpClient.delete(`${BASE_URL}/${lessonId}`);
  },
};
```

## Query keys and hooks (`lesson/hooks/`)

```ts
// lesson/hooks/lesson-keys.ts
import type { LessonSearchRequest } from '../types/lesson.types';

export const lessonKeys = {
  all: ['lessons'] as const,
  lists: () => [...lessonKeys.all, 'list'] as const,
  list: (params: LessonSearchRequest) => [...lessonKeys.lists(), params] as const,
  details: () => [...lessonKeys.all, 'detail'] as const,
  detail: (lessonId: number) => [...lessonKeys.details(), lessonId] as const,
};
```

```ts
// lesson/hooks/use-lesson-queries.ts
import { keepPreviousData, useMutation, useQuery, useQueryClient } from '@tanstack/react-query';

import { toast } from '@/global/store/use-toast-store';

import { lessonService } from '../services/lesson-service';
import type { LessonSearchRequest, LessonUpdateRequest } from '../types/lesson.types';
import { lessonKeys } from './lesson-keys';

export function useLessonList(params: LessonSearchRequest) {
  return useQuery({
    queryKey: lessonKeys.list(params),
    queryFn: ({ signal }) => lessonService.getLessons(params, signal),
    // Keep the old page visible while the next page loads.
    placeholderData: keepPreviousData,
  });
}

export function useLesson(lessonId: number | undefined) {
  return useQuery({
    queryKey: lessonKeys.detail(lessonId ?? 0),
    queryFn: ({ signal }) => lessonService.getLesson(lessonId ?? 0, signal),
    enabled: lessonId !== undefined,
  });
}

export function useUpdateLesson(lessonId: number) {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (request: LessonUpdateRequest) => lessonService.updateLesson(lessonId, request),
    onSuccess: async (updated) => {
      queryClient.setQueryData(lessonKeys.detail(lessonId), updated);
      await queryClient.invalidateQueries({ queryKey: lessonKeys.lists() });
      toast.success('저장했어요.');
    },
  });
}

export function useDeleteLesson() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (lessonId: number) => lessonService.deleteLesson(lessonId),
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: lessonKeys.lists() });
      toast.success('삭제했어요.');
    },
  });
}
```

Errors are already handled by the global `MutationCache` (toast, 401). Add `onError` only for screen-specific handling.

## URL state for lists

```ts
// lesson/hooks/use-lesson-search-params.ts
import { useSearchParams } from 'react-router';

import { LESSON_STATUSES, type LessonSearchRequest, type LessonStatus } from '../types/lesson.types';

const DEFAULT_PAGE_SIZE = 20;

function toStatus(value: string | null): LessonStatus | undefined {
  return LESSON_STATUSES.find((status) => status === value);
}

/** Page and filters live in the URL so refresh and shared links keep them. */
export function useLessonSearchParams() {
  const [searchParams, setSearchParams] = useSearchParams();

  const params: LessonSearchRequest = {
    page: Number(searchParams.get('page') ?? 0),
    size: DEFAULT_PAGE_SIZE,
    subjectCode: searchParams.get('subjectCode') ?? undefined,
    status: toStatus(searchParams.get('status')),
  };

  function setPage(page: number): void {
    setSearchParams((previous) => {
      previous.set('page', String(page));
      return previous;
    });
  }

  return { params, setPage };
}
```

## Zustand domain store (`lesson/store/use-lesson-player-store.ts`)

Client-only state shared by several components of one screen. Server data stays in queries.

```ts
import { create } from 'zustand';
import { useShallow } from 'zustand/react/shallow';

type AnswerResult = 'correct' | 'wrong';

interface LessonPlayerState {
  readonly currentIndex: number;
  readonly results: readonly AnswerResult[];
  readonly hearts: number;
  readonly actions: {
    readonly recordAnswer: (result: AnswerResult) => void;
    readonly next: () => void;
    readonly reset: (hearts: number) => void;
  };
}

const useLessonPlayerStore = create<LessonPlayerState>()((set) => ({
  currentIndex: 0,
  results: [],
  hearts: 5,
  actions: {
    recordAnswer: (result) =>
      set((state) => ({
        results: [...state.results, result],
        hearts: result === 'wrong' ? Math.max(0, state.hearts - 1) : state.hearts,
      })),
    next: () => set((state) => ({ currentIndex: state.currentIndex + 1 })),
    reset: (hearts) => set({ currentIndex: 0, results: [], hearts }),
  },
}));

export const useCurrentIndex = (): number => useLessonPlayerStore((state) => state.currentIndex);
export const useHearts = (): number => useLessonPlayerStore((state) => state.hearts);
export const useLessonPlayerActions = (): LessonPlayerState['actions'] =>
  useLessonPlayerStore((state) => state.actions);

/** Derived values come from selectors, not stored fields. */
export const useScore = (): { correct: number; total: number } =>
  useLessonPlayerStore(
    useShallow((state) => ({
      correct: state.results.filter((result) => result === 'correct').length,
      total: state.results.length,
    })),
  );
```

## Form (`lesson/components/LessonForm.tsx`)

```ts
// lesson/types/lesson.schema.ts
import { z } from 'zod';

export const lessonFormSchema = z.object({
  title: z.string().trim().min(1, '제목을 입력해 주세요.').max(100, '100자 이내로 입력해 주세요.'),
  subjectCode: z.string().min(1, '과목을 선택해 주세요.'),
});

export type LessonFormValues = z.infer<typeof lessonFormSchema>;
```

```tsx
import { zodResolver } from '@hookform/resolvers/zod';
import { useForm } from 'react-hook-form';

import { Button } from '@/global/components/ui/Button';
import { FormField } from '@/global/components/ui/FormField';
import { Input } from '@/global/components/ui/Input';
import { ERROR_CODES, isAppError } from '@/global/error/app-error';

import { useUpdateLesson } from '../hooks/use-lesson-queries';
import { lessonFormSchema, type LessonFormValues } from '../types/lesson.schema';

interface LessonFormProps {
  readonly lessonId: number;
  readonly defaultValues: LessonFormValues;
}

export function LessonForm({ lessonId, defaultValues }: LessonFormProps) {
  const updateLesson = useUpdateLesson(lessonId);
  const {
    register,
    handleSubmit,
    setError,
    formState: { errors },
  } = useForm<LessonFormValues>({
    resolver: zodResolver(lessonFormSchema),
    defaultValues,
    mode: 'onBlur',
  });

  function onSubmit(values: LessonFormValues): void {
    updateLesson.mutate(values, {
      onError: (error) => {
        // Backend @Valid failure: show it on the form instead of a toast.
        if (isAppError(error) && error.code === ERROR_CODES.INVALID_INPUT_VALUE) {
          setError('root', { message: error.message });
        }
      },
    });
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate className="space-y-5">
      <FormField id="title" label="제목" error={errors.title?.message}>
        {(field) => <Input {...field} {...register('title')} />}
      </FormField>
      <FormField id="subjectCode" label="과목" error={errors.subjectCode?.message}>
        {(field) => (
          <select {...field} {...register('subjectCode')}>
            <option value="">선택</option>
            <option value="SW_DESIGN">소프트웨어 설계</option>
          </select>
        )}
      </FormField>
      {errors.root?.message && (
        <p role="alert" className="text-sm text-danger">
          {errors.root.message}
        </p>
      )}
      <Button type="submit" disabled={updateLesson.isPending}>
        저장
      </Button>
    </form>
  );
}
```
