# Testing Examples

Setup files (`src/test/setup.ts`, `msw-server.ts`) are in `project-setup.md`.

## renderWithProviders (`src/test/render.tsx`)

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { render } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import type { ReactElement } from 'react';
import { createMemoryRouter, RouterProvider } from 'react-router';

/** Fresh QueryClient per test, no retries, real router. */
export function renderWithProviders(ui: ReactElement, { route = '/' }: { route?: string } = {}) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false }, mutations: { retry: false } },
  });
  const router = createMemoryRouter([{ path: '*', element: ui }], { initialEntries: [route] });
  return {
    user: userEvent.setup(),
    ...render(
      <QueryClientProvider client={queryClient}>
        <RouterProvider router={router} />
      </QueryClientProvider>,
    ),
  };
}
```

## MSW helpers (`src/test/api.ts`)

Return the same `ApiResponse<T>` JSON the backend sends.

```ts
import { HttpResponse } from 'msw';

import type { PageResponse } from '@/global/types/api.types';

export function ok<T>(data: T) {
  return HttpResponse.json({ success: true, code: 'SUCCESS', message: 'OK', data, timestamp: '' });
}

export function fail(status: number, code: string, message: string) {
  return HttpResponse.json(
    { success: false, code, message, data: null, timestamp: '' },
    { status },
  );
}

export function page<T>(content: readonly T[], number = 0, size = 20): PageResponse<T> {
  return {
    content,
    page: { size, number, totalElements: content.length, totalPages: content.length > 0 ? 1 : 0 },
  };
}
```

## Fixture (`lesson/lesson.fixture.ts`)

```ts
import type { LessonResponse } from './types/lesson.types';

export function createLessonFixture(overrides: Partial<LessonResponse> = {}): LessonResponse {
  return {
    lessonId: 1,
    title: '요구사항 확인',
    subjectCode: 'SW_DESIGN',
    status: 'AVAILABLE',
    questionCount: 10,
    ...overrides,
  };
}
```

## Pure function test

```ts
// lesson/utils/lesson-utils.test.ts
import { describe, expect, it } from 'vitest';

import { calculateStars } from './lesson-utils';

describe('calculateStars', () => {
  it.each([
    { correct: 10, total: 10, expected: 3 },
    { correct: 8, total: 10, expected: 2 },
    { correct: 5, total: 10, expected: 1 },
    { correct: 0, total: 10, expected: 0 },
  ])('gives $expected stars for $correct/$total', ({ correct, total, expected }) => {
    // When
    const stars = calculateStars(correct, total);

    // Then
    expect(stars).toBe(expected);
  });
});
```

## Component test with MSW

```tsx
// lesson/components/LessonListView.test.tsx
import { screen } from '@testing-library/react';
import { http } from 'msw';
import { describe, expect, it } from 'vitest';

import { fail, ok, page } from '@/test/api';
import { server } from '@/test/msw-server';
import { renderWithProviders } from '@/test/render';

import { createLessonFixture } from '../lesson.fixture';
import { LessonListView } from './LessonListView';

describe('LessonListView', () => {
  it('shows lessons returned by the server', async () => {
    // Given
    server.use(
      http.get('/api/lessons', () => ok(page([createLessonFixture({ title: '요구사항 확인' })]))),
    );

    // When
    renderWithProviders(<LessonListView />);

    // Then
    expect(await screen.findByText('요구사항 확인')).toBeInTheDocument();
  });

  it('shows the empty state when there are no lessons', async () => {
    // Given
    server.use(http.get('/api/lessons', () => ok(page([]))));

    // When
    renderWithProviders(<LessonListView />);

    // Then
    expect(await screen.findByText('아직 레슨이 없어요')).toBeInTheDocument();
  });

  it('shows the server message when loading fails', async () => {
    // Given
    server.use(http.get('/api/lessons', () => fail(500, 'C002', '잠시 후 다시 시도해 주세요.')));

    // When
    renderWithProviders(<LessonListView />);

    // Then
    expect(await screen.findByText('잠시 후 다시 시도해 주세요.')).toBeInTheDocument();
  });

  it('requests the page from the URL', async () => {
    // Given
    let requestedPage: string | null = null;
    server.use(
      http.get('/api/lessons', ({ request }) => {
        requestedPage = new URL(request.url).searchParams.get('page');
        return ok(page([createLessonFixture()], 2));
      }),
    );

    // When
    renderWithProviders(<LessonListView />, { route: '/?page=2' });
    await screen.findByText('요구사항 확인');

    // Then
    expect(requestedPage).toBe('2');
  });
});
```

## Mutation test

```tsx
it('sends PUT with the edited title', async () => {
  // Given
  let body: unknown = null;
  server.use(
    http.put('/api/lessons/1', async ({ request }) => {
      body = await request.json();
      return ok(createLessonFixture({ title: '새 제목' }));
    }),
  );
  const { user } = renderWithProviders(
    <LessonForm lessonId={1} defaultValues={{ title: '옛 제목', subjectCode: 'SW_DESIGN' }} />,
  );

  // When
  await user.clear(screen.getByLabelText('제목'));
  await user.type(screen.getByLabelText('제목'), '새 제목');
  await user.click(screen.getByRole('button', { name: '저장' }));

  // Then
  await waitFor(() => expect(body).toEqual({ title: '새 제목', subjectCode: 'SW_DESIGN' }));
});
```

## Time

```ts
import { afterEach, beforeEach, vi } from 'vitest';

beforeEach(() => {
  vi.useFakeTimers({ toFake: ['Date'] });
  vi.setSystemTime(new Date('2026-12-15T09:00:00+09:00'));
});
afterEach(() => {
  vi.useRealTimers();
});
```

Fake only `Date` so `userEvent` and MSW timers keep working. Prefer passing `now` into pure functions.
