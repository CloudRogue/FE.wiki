# 파일/폴더 네이밍

- **파일명은 `소문자-소문자`(kebab-case)** 를 기본으로 합니다.
    - 예: `user-card.tsx`, `auth-service.ts`, `use-fetch.ts`
- **컴포넌트 파일 내부의 컴포넌트명은 PascalCase**
    - 예: `function UserCard() { ... }`
- **훅(Hook)**: `use-무엇.ts` (파일명), `use무엇` (함수명)
- **테스트 파일**: `.test.ts` 또는 `.test.tsx`
- **스타일 파일**: CSS Modules 사용 시 `.module.css` (또는 `.module.scss`)
- **폴더명** 역시 kebab-case를 기본으로 합니다.

> 예외: 환경설정/최상위 파일([README.md](http://readme.md/), .eslintrc.cjs, tsconfig.json 등)은 관례 유지
> 

# 코딩 컨벤션 (TypeScript + React)

### 기본 원칙

- **TypeScript를 우선 적용**: `any` 금지(불가피할 때 최소화하고 `TODO` 남김)
- **함수형 컴포넌트 + 훅** 우선, 클래스 컴포넌트 사용 금지
- **불변성** 유지, 상태 최소화, 단방향 데이터 흐름
- **사이드이펙트는 훅 내부로** (`useEffect`, 커스텀 훅)

### React 규칙

- 컴포넌트 파일당 **기능 1개 원칙** (큰 컴포넌트는 분리)
- Props는 **명시적 타입** + `memo`/`useMemo`/`useCallback`은 필요 시에만
- DOM 접근은 `ref` 우선, 직접 조작 최소화
- 접근성(a11y) 준수: `alt`, `aria-*` 속성, 키보드 포커스 고려

### 상태 관리

- 범용: React Query/훅 중심
- 전역 상태가 필요할 때만 상태관리 라이브러리 도입 (Zustand)

### 예시 스니펫

```tsx
// 명시적 타입 + type-only import
import type { User } from '@/types/user';

type Props = { user: User };

export function UserCard({ user }: Props) {
  return <div>{user.name}</div>;
}
```

# 타입 import 시 **type 확인** 필수

- **type-only import**를 기본으로 사용합니다.
    - 예: `import type { User } from '@/types'`

# 폴더 구조

[[참고 링크](https://happhee-dev.tistory.com/51)](https://happhee-dev.tistory.com/51)

### **A. API 레이어 (서버 통신)**

- api/ **폴더 내 구성**
    - 기능.action.ts: Server Actions 또는 Mutation (POST/PUT/DELETE) 로직.
    - 기능.queries.ts: React Query / Fetch 기반 조회 (GET) 로직.
    - *예시:* src/features/auth/api/login.action.ts*,* src/entities/theme/api/theme-list.queries.ts

### **B. Model 레이어 (데이터 정의)**

- model/ **폴더 내 구성**
    - 기능.schema.ts: Zod/Valibot 등 런타임 검증 스키마.
    - 기능.types.ts: 순수 TypeScript 인터페이스 및 타입 정의.

```bnf
├── app/                           # Next.js 라우팅 전용
│   ├── _providers/                # 전역 Provider
│   │   ├── query-provider.tsx
│   ├── (public)/                  # 라우트 그룹
│   │   ├── layout.tsx
│   │   ├── page.tsx               # => src/pages/home 로 위임
│   │   └── themes/
│   │       ├── page.tsx           # => src/pages/themes 로 위임
│   │       └── [id]/
│   │           └── page.tsx       # => src/pages/theme-detail 로 위임
│   ├── api/                       # Route Handlers가 필요할 때만
│   │   └── health/route.ts
│   ├── layout.tsx
│   └── error.tsx
│   └── loading.tsx
│   └── page.tsx
│
├── src/
│   ├── _app/                       # FSD app (전역 설정/초기화, Next app이 아님)
│   │   ├── styles/                # global.css 및 폰트 등
│   │   ├── config/
│   │   └── index.ts
│   │
│   ├── _pages/                     # 라우트 단위 조립(컴포지션)
│   │   ├── themes/
│   │   │   ├── ui/
│   │   │   │   └── themes-page.tsx
│   │   │   └── index.ts
│   │   └── theme-detail/
│   │       ├── ui/
│   │       │   └── theme-detail-page.tsx
│   │       └── index.ts
│   │
│   ├── widgets/                   # features들의 의미 있는 블록
│   │   └── theme-management/
│   │       ├── ui/
│   │       └── index.ts
│   │
│   ├── features/                  # 변하는 데이터(POST/PUT/DELETE)
│   │   └── theme/
│   │       ├── api/               # Server Actions / mutation 호출
│   │       │   └── actions.ts
│   │       ├── model/             # 상태/데이터 변환(비즈 로직)
│   │       │   └── transform.ts
│   │       ├── lib/               # UI 파생 로직/보조 유틸
│   │       │   └── use-checked-list.ts
│   │       ├── ui/
│   │       │   └── create-theme-button.tsx
│   │       └── index.ts
│   │
│   ├── entities/                  # 보여주는 데이터(GET)
│   │   └── theme/
│   │       ├── api/               # query(fetch) 함수
│   │       │   └── queries.ts
│   │       ├── model/             # 타입/정규화/selector
│   │       ├── lib/               # 순수 계산/포맷 등
│   │       ├── ui/                # 엔티티 프리미티브 UI(카드/리스트 아이템 등)
│   │       └── index.ts
│   │
│   └── shared/                    # 도메인 비종속 공통
│   │   ├── api/                   # fetch client, baseQuery, interceptors 등
│   │   ├── ui/                    # design system / 공용 컴포넌트
│   │   ├── layout/                # layout 공용 컴포넌트 
│   │   ├── lib/                   # 공용 유틸, date/format 등
│   │   ├── config/                # env schema 등
│   │   ├── constants/             # 상수
│   │   └── types/
│   │
│   └── stories/                   # storybook
|
├── .gitignore
├── .prettierrc
├── docker-compose.yml
├── Dockerfile.dev
├── eslint.config.mjs
├── jest.config.ts
├── next.config.js
├── package-lock.json
├── package.json
├── postcss.config.mjs
├── posinstall.mjs
├── README.md
├── tsconfig.json
├── vitest.config.ts
└── vitest.shims.d.ts
```

## 왜 `app/`이랑 `src/`를 분리했는가

- Next.js(App Router)는 **`app/` 폴더 아래 구조가 곧 라우트 규칙**이다.
    
    그래서 FSD의 레이어(app/pages/widgets/...)를 그대로 `app/`에 풀어버리면, 라우팅 규칙이랑 섞이면서 구조가 금방 꼬이게 된다.
    
- 반대로 FSD는 레이어/슬라이스를 **평탄하게 유지**하는 게 핵심인데, Next `app/`은 “라우트 기준 폴더링”이라 방향이 달르다.
    
    그래서 **`app/`은 라우팅만 담당**하고, 진짜 FSD 레이어는 **`src/` 아래**로 빼는 방식이 제일 깔끔하다!
    
- 그리고 Next의 `app`이랑 FSD의 `app`은 역할이 달라서 이름부터 헷갈릴 수 있기 떄문에, “Next 라우팅 app”은 루트 `app/`, “FSD app 레이어”는 `src/app/`로 분리해서 충돌을 아예 막는 쪽으로 진행했다.

---

### 1) `features` = 서버 상태를 바꾸는 쪽 (Mutation)

- POST/PUT/PATCH/DELETE 같이 **뭔가가 바뀌는 요청**은 `features`
- Next.js 15 기준으론 이런 건 **Server Actions**로 두는 게 제일 자연스러움
- 위치 예시: `src/features/<domain>/api/actions.ts`

### 2) `entities` = 서버 상태를 읽는 쪽 (Query)

- GET처럼 **조회만 하는 요청**은 `entities`
- 위치 예시: `src/entities/<domain>/api/queries.ts`
- UI도 여기엔 “엔티티 카드/리스트 아이템” 같은 **도메인 원자 UI**까지만 두고, 페이지 조립은 `pages/widgets`에서 하는 걸 추천

### 3) `widgets` = features를 묶어서 의미 있는 블록

- “생성 버튼 + 리스트 + 필터” 같이, **여러 features/entities를 합쳐서 화면 단위 블록**이 되면 `widgets`
- 위치 예시: `src/widgets/<widget>/...`

### 4) `shared` = 도메인 비종속 공통

- 여러 도메인에서 재사용하고, 특정 도메인 의미가 없어도 자연스러우면 `shared`
- 예: fetch client, 디자인 시스템 버튼/모달, 공용 유틸, env config 등

---

## 사용 예시

### 1) `app/`에서는 페이지를 직접 만들기보다 `src/pages`로 위임

```tsx
// app/(public)/themes/page.tsx
import {ThemesPage } from "@/src/pages/themes";

export default function Page() {
	return <ThemesPage />;
}
```

### 2) `src/pages`는 조립만 담당

```tsx
// src/pages/themes/ui/themes-page.tsx
import { ThemeList } from "@/src/entities/theme";
import { CreateThemeButton } from "@/src/features/theme";

export function ThemesPage() {
  return (
    <>
      <CreateThemeButton />
      <ThemeList />
    </>
  );
}
```

### 3) mutation은 `features` + Server Actions로

```tsx
// src/features/theme/api/actions.ts
"use server";

export async function createTheme(formData: FormData) {
  // POST 호출 or DB 작업
}
```

- 각 슬라이스는 **public API를 `index.ts`로만 열기**
    - 그 외 파일을 상대경로로 막 import 하는 건 금지
    - 예: `src/features/theme/index.ts`에서만 export 관리
- 의존성 방향(대략 이거만 지켜도 사고 확 줄어)
    - `pages -> widgets/features/entities/shared`
    - `widgets -> features/entities/shared`
    - `features -> entities/shared` (필요하면)
    - `entities -> shared`
    - `shared -> shared 내부`
- `shared`로 올리는 기준
    - “2개 이상 도메인에서 재사용”
    - “도메인 의미를 지워도 자연스러움”