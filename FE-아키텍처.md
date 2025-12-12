## 1. 프론트엔드(Next) 폴더 구조 & 컨벤션 아키텍처

### 1) 기본 사고방식

* `app/` = **라우팅/페이지/레이아웃 레이어**
* `features/` = **도메인(기능) 별 모듈 레이어**
* `components/`, `lib/`, `providers/` = **공통 기술 레이어**

**규칙 한 줄**

> “URL / 화면 구조는 `app/`에서, 도메인 로직·UI는 `features/`에서.”

---

### 2) 폴더 구조

```txt
src/
 ├─ app/                            # [라우팅 영역]
 │   ├─ (auth)/                     # 로그인/회원가입 관련 그룹
 │   │   ├─ login/
 │   │   │   └─ page.tsx
 │   │   └─ signup/
 │   │   │   └─ page.tsx
 │   ├─ community/                  # 게시판 라우트
 │   │   └─ [id]/
 │   │       └─ page.tsx
 │   ├─ post/                       # 글쓰기 라우트
 │   │   └─ page.tsx
 │   ├─ mypage/                     # 마이페이지 라우트
 │   │   └─ page.tsx
 │   ├─ layout.tsx                  # Root Layout
 │   └─ page.tsx                    # 메인 페이지
 │
 ├─ features/                       # [핵심] 기능별 로직 및 컴포넌트 모음
 │   ├─ auth/                       # 인증 관련 (로그인/회원가입)
 │   │   ├─ components/
 │   │   │   ├─ LoginForm.tsx       
 │   │   │   └─ SignupForm.tsx      
 │   │   └─ types.ts
 │   │
 │   ├─ users/
 │   │    ├─ api/
 │   │    │    └─ client.ts       # Spring API 호출
 │   │    ├─ queries.ts           # React Query 훅
 │   │    ├─ store.ts             # Zustand (필요하면, 우선은 학습 목적으로 수동으로 데이터를 rerendering 하지만 어느정도 쉬워지면 zustand 상태관리를 시도해본다.)
 │   │    ├─ components/
 │   │    │    ├─ UserList.tsx
 │   │    │    └─ UserForm.tsx
 │   │    ├─ types.ts
 │   │    └─ index.ts             # barrel export(선택)
 │   │
 │   ├─ posts/                      # 게시글 관련
 │   │   ├─ components/
 │   │   │   ├─ RecentPostList.tsx  
 │   │   │   ├─ PostForm.tsx        
 │   │   │   └─ PostCard.tsx        
 │   │   └─ types.ts
 │   │
 │   └─ community/                  # 커뮤니티/채팅 관련
 │       ├─ components/
 │       │   ├─ PopularChatList.tsx 
 │       │   └─ ChatRoomCard.tsx
 │       │   └─ CommunityBoard.tsx    
 │       └─ types.ts
 │
 ├─ components/                     # [공통] 재사용 가능한 UI 모음
 │   ├─ ui/                         
 │   │   ├─ button.tsx
 │   │   ├─ card.tsx
 │   │   └─ ...
 │   └─ layout/                     
 │       └─ Navigation.tsx          
 │
 ├─ lib/                            # [유틸] 설정 및 도구
 │   ├─ utils.ts                    
 │   ├─ http.ts                   # HTTP 래퍼 (Next → Spring)
 │   ├─ env.client.ts
 │   ├─ env.server.ts
 │   └─ constants.ts                
 │
 ├─ providers/
 │   └─ AppProviders.tsx          # React Query, Theme 등
 │
 ├─ styles/
 │   ├─ globals.css # 다크모드/라이트모드는 => 추가 구현 형태
 │   └─ ...
 │
 └─ types/                          # [전역 타입]
     └─ global.ts
```

---

### 3) 프론트 컨벤션 요령

* 파일 네이밍

  * 컴포넌트: `PascalCase` (`UserList.tsx`)
  * 훅: `useXxx.ts` (`useUsersQuery.ts`)
  * Zustand store: `store.ts` or `userStore.ts`
* “use client” 위치

  * 최대한 **아래쪽 컴포넌트**에만 붙이기
  * `page.tsx`는 웬만하면 서버 컴포넌트로 두고,
    클라이언트 상호작용은 `features/.../components/xxx`에서 처리
* 도메인 이름 통일

  * 프론트 `features/users` ↔ 백엔드 `domain.user`
    → 요구사항/기능정의서의 **기능 ID랑 이름 맞추기**

---

