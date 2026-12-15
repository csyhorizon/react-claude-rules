# Claude Code 가이드: React 프론트엔드

Claude Code에서 사용할 React(SPA) 프론트엔드 규칙 모음입니다. Spring 백엔드 규칙 가이드와 같은 형식입니다.
프로젝트 루트에 `.claude/` 폴더를 복사해서 사용합니다. 백엔드 규칙과 함께 쓰면 `rules/`, `docs/`, `skills/` 아래에 합쳐집니다.
Gemini CLI도 함께 쓰면 `GEMINI.md`도 프로젝트 루트에 복사합니다. 이미 `GEMINI.md`가 있으면 내용을 합칩니다.

`ai-guide/nextjs`에서 React에 쓸 수 있는 내용만 추렸습니다. 감사 필드(`kbrdrId`, `inptDt` 등)와 관련 규칙은 모두 뺐고,
HTTP 메서드는 Spring 컨트롤러 템플릿(GET/POST/PUT/DELETE)에 맞췄습니다.

## 구성

```
GEMINI.md            # Gemini CLI 진입점: rules를 import, docs는 필요할 때 읽도록 안내
.claude/
├── rules/react/     # 작업 중인 파일 경로에 따라 자동 로드되는 규칙
├── docs/react/      # 필요할 때만 읽는 코드 예제와 설정
└── skills/          # 반복 작업 절차 (/이름 으로 실행)
```

## Claude Code와 Gemini CLI

| | Claude Code | Gemini CLI |
| :--- | :--- | :--- |
| 규칙 로드 | `.claude/rules/`를 파일 경로(`paths:`)에 맞을 때만 자동 로드 | `GEMINI.md`의 `@` import로 규칙 6개를 항상 로드 (약 22KB) |
| 예제 | 규칙에 적힌 경로를 보고 필요할 때 읽음 | `GEMINI.md`의 표를 보고 필요할 때 읽음 |
| skill | `/react-domain-scaffold` | `GEMINI.md`가 `SKILL.md` 절차를 따르도록 안내 |

규칙 원본은 `.claude/` 한 곳에만 둡니다. `GEMINI.md`에 규칙 내용을 복사하지 않습니다.

| 구분 | 로드 시점 | 역할 |
| :--- | :--- | :--- |
| `rules/` | 매칭되는 파일 작업 시 | 반드시 지킬 규칙 |
| `docs/` | 규칙에서 참조할 때 | 코드 예제, 템플릿, 초기 설정 |
| `skills/` | 호출하거나 작업 내용이 맞을 때 | 단계별 작업 절차 |

규칙이 충돌하면 `CLAUDE.md`가 우선합니다. 화면 디자인 값은 프로젝트의 `DESIGN.md`가 우선합니다.

## rules/react

| 파일 | 적용 대상 | 내용 |
| :--- | :--- | :--- |
| `00-overview.md` | `src/**` TS/TSX, `package.json`, Vite·TS 설정 | 스택, 폴더 구조, 네이밍, 백엔드 연동 규격, 레이어 책임, 공통 정책 |
| `typescript-style.md` | TS/TSX | 모듈, 제어 흐름, 네이밍, 주석, 타입 설계 |
| `components-ui.md` | TSX, CSS | 컴포넌트 설계, effect 사용, 화면 상태, Tailwind, 접근성 |
| `state-network.md` | services, hooks, store, api, types, Form 컴포넌트 | 상태 위치 선택, httpClient, 에러, TanStack Query, Zustand, 폼 |
| `testing-refactoring.md` | TS/TSX | 테스트 대상과 방법, 기존 코드 변경 절차, 리팩터링 |
| `security.md` | auth, api, 라우터, env, 배포 설정 | 인증 추상화, XSS, 환경 변수, 정적 배포 |

## docs/react

| 파일 | 내용 |
| :--- | :--- |
| `project-setup.md` | 패키지 목록, scripts(`verify`), `vite.config.ts`, tsconfig, ESLint, Prettier, 테스트 설정, App/라우터, Docker+nginx |
| `common-base-signatures.md` | `ApiResponse`, `PageResponse`, `AppError`, `httpClient`, `queryClient`, 현재 사용자, `cn`, 포매터, 토스트 |
| `state-network-examples.md` | 한 도메인 전체 흐름: 타입 → 서비스 → 쿼리 키 → 훅 → URL 상태 → Zustand → 폼 |
| `component-examples.md` | `Button`(cva), `Input`, `FormField`, `Skeleton`, `EmptyState`, `ConfirmDialog`, `ToastViewport` |
| `testing-examples.md` | `renderWithProviders`, MSW 헬퍼, 픽스처, 순수 함수·컴포넌트·mutation 테스트 |

## 표준 셋업

| 역할 | 선택 |
| :--- | :--- |
| 빌드 | Vite + React 19 + TypeScript 5 (`strict`, `noUncheckedIndexedAccess`) |
| 라우팅 | React Router (`react-router`) |
| 서버 상태 | TanStack Query |
| 클라이언트 상태 | Zustand (공유가 필요한 UI 상태만) |
| HTTP | Axios, 단일 `httpClient` |
| 폼 | React Hook Form + Zod |
| 스타일 | Tailwind CSS v4 + `cn` + `cva`, 토큰은 `@theme` |
| 테스트 | Vitest + React Testing Library + MSW |
| 품질 | ESLint + Prettier, 완료 확인은 `npm run verify` |

## 적용 원칙

- **백엔드 규격과 맞춤**: `ApiResponse<T>` 언래핑, Spring `Page<T>`(VIA_DTO) 형식, `ErrorCode`(`C001` 등) 매핑.
- **HTTP 메서드**: 백엔드 컨트롤러를 따름. 기본은 GET 조회, POST 생성, PUT 수정, DELETE 삭제. PATCH는 백엔드가 쓸 때만.
- **사용자 ID 전송 금지**: 백엔드가 세션/토큰에서 읽음.
- **공통 모듈이 없으면 묻기**: Spring 규칙과 같은 정책. 승인되면 `common-base-signatures.md`대로 생성.
- **새 라이브러리 추가 전 묻기**.
- **포매팅은 도구에 맡김**: 들여쓰기·줄 길이·import 정렬 규칙은 Prettier/ESLint 설정으로 옮기고 규칙 문서에서 뺐습니다.

## nextjs 가이드에서 바뀐 점

| 항목 | nextjs 가이드 | react 가이드 |
| :--- | :--- | :--- |
| 서버 컴포넌트, `next/*`, middleware, rewrites | 있음 | 삭제 (SPA). 프록시는 Vite `server.proxy`, 운영은 nginx |
| 감사 필드, `canModifyResource(kbrdrId)`, `delYn` 표시 | 있음 | 삭제 |
| HTTP 메서드 | GET/POST/DELETE만, 수정은 POST | 백엔드와 동일 (PUT 수정) |
| 페이징 | `items/totalCount/hasNext` | Spring `content/page` (0부터 시작) |
| 서버 데이터 | 직접 만든 훅 + AbortController | TanStack Query |
| 폼 검증 | 순수 함수 | React Hook Form + Zod |
| 색상 | `slate-900/600/400`, `bg-red-600` 고정 | 테마 토큰(`text-ink`, `bg-danger`), `DESIGN.md` 우선 |
| 공통 모듈 없을 때 | 자동 생성 | 묻기 (Spring과 동일) |
| 읽는 방식 | 전체 문서를 먼저 다 읽기 | 파일 경로별 자동 로드, 예제는 필요할 때만 |
| 분량 | 약 3,600줄, 한국어 + 도서 인용 | 영어, 규칙만 |

## skills

| skill | 용도 |
| :--- | :--- |
| `react-domain-scaffold` | 새 화면/도메인 생성 (입력 확인 → 프로젝트 확인 → 계획 확인 → 생성 → 테스트 → verify) |

예: `/react-domain-scaffold lesson 레슨 목록과 풀이 화면`

## 분량 기준

- 항상 로드되는 파일은 짧게 유지합니다. Claude Code 문서는 `CLAUDE.md`를 파일당 200줄 이하로 권장합니다.
- 이 저장소의 규칙 파일은 모두 120줄 이하이고, 긴 예제는 필요할 때만 읽는 `docs/`로 분리했습니다.
- 줄 하나는 200자 이하로 유지합니다.

## 향후 검토

- 첫 프로젝트 적용 시 `docs/` 예제 코드가 `npm run verify`를 통과하는지 확인하고 수정
- 컨텍스트 사용량 측정 후 이 README에 추가 (Spring README와 같은 형식)
- 추가 skill 후보: `react-form`, `react-review`
