## 1. 프론트엔드(Next) 폴더 구조 & 컨벤션 아키텍처

### 1) 기본 사고방식

* `app/` = **라우팅/페이지/레이아웃 레이어**
* `features/` = **도메인(기능) 별 모듈 레이어**
* `components/`, `lib/`, `providers/` = **공통 기술 레이어**

**규칙 한 줄**

> “URL / 화면 구조는 `app/`에서, 도메인 로직·UI는 `features/`에서.”

---

### 2) 예시 폴더 구조

```txt
src/
 ├─ app/
 │   ├─ (public)/                 # 비로그인 영역
 │   │    ├─ layout.tsx
 │   │    └─ page.tsx
 │   ├─ (auth)/
 │   │    └─ login/
 │   │         └─ page.tsx
 │   ├─ (dashboard)/
 │   │    ├─ layout.tsx
 │   │    └─ users/
 │   │         └─ page.tsx
 │   └─ layout.tsx                # Root layout
 │
 ├─ features/
 │   ├─ users/
 │   │    ├─ api/
 │   │    │    └─ client.ts       # Spring API 호출
 │   │    ├─ queries.ts           # React Query 훅
 │   │    ├─ store.ts             # Zustand (필요하면)
 │   │    ├─ components/
 │   │    │    ├─ UserList.tsx
 │   │    │    └─ UserForm.tsx
 │   │    ├─ types.ts
 │   │    └─ index.ts             # barrel export(선택)
 │   ├─ posts/
 │   │    └─ ...
 │   └─ ...
 │
 ├─ components/
 │   ├─ ui/                       # 버튼, 모달 등 공통 UI
 │   └─ layout/                   # 헤더, 풋터 등
 │
 ├─ lib/
 │   ├─ http.ts                   # HTTP 래퍼 (Next → Spring)
 │   ├─ env.client.ts
 │   ├─ env.server.ts
 │   └─ utils.ts
 │
 ├─ providers/
 │   └─ AppProviders.tsx          # React Query, Theme 등
 │
 ├─ styles/
 │   ├─ globals.css
 │   └─ ...
 └─ types/
     └─ global.ts
```

---

### 3) 프론트 컨벤션 요령

* **파일 네이밍**

  * 컴포넌트: `PascalCase` (`UserList.tsx`)
  * 훅: `useXxx.ts` (`useUsersQuery.ts`)
  * Zustand store: `store.ts` or `userStore.ts`
* **“use client” 위치**

  * 최대한 **아래쪽 컴포넌트**에만 붙이기
  * `page.tsx`는 웬만하면 서버 컴포넌트로 두고,
    클라이언트 상호작용은 `features/.../components/xxx`에서 처리
* **도메인 이름 통일**

  * 프론트 `features/users` ↔ 백엔드 `domain.user`
    → 요구사항/기능정의서의 **기능 ID랑 이름 맞추기**

---


