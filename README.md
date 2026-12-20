# 🤰 NESTEP 임신·출산 통합 케어 플랫폼 - 산모용 웹 Frontend

**임신·출산 통합 케어 서비스 NESTEP**의 산모용 웹 프론트엔드입니다.
임신 정보 관리, 캘린더, 검진·증상 기록, AI 위험도 확인, 병원 찾기, 커뮤니티, 베이비샵, 정부 지원 정책 안내까지 제공합니다.

<br>

## ✨ 주요 기능

### 👩 산모 · 보호자
| 기능 | 설명 |
|---|---|
| **소셜 로그인 · 온보딩** | 카카오 · 네이버 · 구글 로그인, 최초 가입 시 추가 정보 입력 |
| **임신 정보 관리** | 임신 등록 · 수정, 출산 예정일 · 임신 주차 표시 |
| **캘린더** | 검진 · 방문 일정 관리 |
| **산전 검진 기록** | 검진 기록 목록 · 상세 조회 |
| **AI 위험도 확인** | 검진 데이터 기반 위험도 예측 결과 확인 |
| **증상 기록** | 오늘의 증상 기록, 증상 이력 · 상세 조회 |
| **마이페이지** | 회원 정보, 알림 목록 |

### 🌐 공통 서비스
| 기능 | 설명 |
|---|---|
| **병원 찾기** | 카카오맵 기반 주변 산부인과 · 병원 검색 |
| **임신 가이드** | 주차별 임신 가이드 |
| **정부 지원 정책** | 지원 정책 목록 · 상세, 신청 기간 안내 |
| **커뮤니티** | 게시글 목록 · 상세 · 작성 · 수정, 댓글 |
| **베이비샵** | 상품 · 카테고리 · 찜 · 장바구니 · 쿠폰 · 주문 · 결제 · 주문 내역 · 리뷰 · 문의 · 고객센터 |

<br>

## 🧰 기술 스택

| 구분 | 기술 |
|---|---|
| **Language** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **Framework** | ![Next.js](https://img.shields.io/badge/Next.js_16_(App_Router)-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black) |
| **Styling** | ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?style=flat-square&logo=shadcnui&logoColor=white) |
| **Server State** | ![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) |
| **Client State** | ![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square) |
| **Form** | ![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white) |
| **Map** | Kakao Map API |
| **Dev Tools** | ESLint, Prettier, Node.js Test Runner |

<br>

## 🏗️ 시스템 구조

```
┌──────────────────────────────┐
│    브라우저 (산모·보호자)      │
└──────────────┬───────────────┘
               ▼
     ┌───────────────────┐
     │  Next.js Frontend │──── Kakao Map API (병원 지도)
     │  (localhost:3000) │
     └─────────┬─────────┘
               │  REST API (fetch · TanStack Query)
               ▼
     ┌───────────────────┐
     │  FastAPI Backend  │──── AI 위험도 예측
     │  (localhost:10000)│
     └───────────────────┘
```

**레이어 구조**: `page.tsx` → `_components(Container)` → `hooks` → `api`
서버 상태는 `TanStack Query`, 로그인 정보 등 전역 상태는 `Zustand`로 관리합니다.

<br>

## 📁 프로젝트 구조

```
frontapp/
├── app/
│   ├── (auth)/                 # 로그인 · 온보딩
│   ├── (public)/               # 로그인 없이 볼 수 있는 화면 (메인 · 커뮤니티 · 병원 · 가이드 · 샵)
│   └── (protected)/            # 로그인이 필요한 화면 (임신 · 기록 · 증상 · 마이페이지)
├── api/                        # 도메인별 API 호출 함수
│   ├── pregnancies/ records/ symptoms/ calender/
│   ├── community/ post/ facilities/ support/ shop/
│   └── auth/ user/ users/ guardians/ clinicians/ care/ visits/ main/
├── components/                 # 공통 컴포넌트 · shadcn/ui
├── hooks/                      # 커스텀 훅
├── stores/                     # Zustand 전역 상태
├── providers/                  # React Query 등 Provider
├── types/ · enums/             # 타입 · 열거형
├── constants/ · lib/           # 상수 · 유틸
├── styles/                     # 폰트 · 테마
├── public/                     # 정적 파일
├── tests/                      # 테스트
└── middleware.ts               # 로그인 경로 가드
```

<br>

## 🔐 인증 · 접근 제어

라우트 그룹으로 화면의 접근 권한을 나눕니다.

| 그룹 | 접근 | 설명 |
|---|---|---|
| `(auth)` | 비로그인 | 로그인 · 가입 추가 정보 입력 |
| `(public)` | 누구나 | 메인, 커뮤니티 조회, 병원 찾기, 임신 가이드, 베이비샵 |
| `(protected)` | 로그인 필요 | 임신 정보, 검진 · 증상 기록, 캘린더, 게시글 작성, 마이페이지 |

- 소셜 로그인은 백엔드의 OAuth 흐름을 사용하고, 로그인 상태는 `refresh_token` 쿠키로 확인합니다.
- `middleware.ts`가 로그인이 필요한 경로에서 쿠키가 없으면 로그인 화면으로 보내고, 로그인 후 원래 가려던 페이지로 돌려보냅니다.
- 미들웨어는 화면 이동만 제어하며, 실제 토큰 검증과 데이터 접근 권한은 백엔드에서 확인합니다.

<br>

## 🗺️ 화면 구성

| 경로 | 설명 |
|---|---|
| `/login`, `/onboarding` | 로그인 · 가입 추가 정보 |
| `/` | 메인 |
| `/pregnancies`, `/pregnancies/new` | 임신 목록 · 등록 |
| `/pregnancies/[pregnancyId]` | 임신 상세 (홈) · 수정(`/update`) |
| `/pregnancies/[pregnancyId]/calendars` | 캘린더 |
| `/pregnancies/[pregnancyId]/records` | 검진 기록 목록 · 상세 |
| `/pregnancies/[pregnancyId]/symptoms` | 증상 기록 · 오늘의 증상(`/today`) |
| `/community`, `/community/[postId]` | 커뮤니티 목록 · 상세 · 작성(`/new`) · 수정(`/edit`) |
| `/facilities` | 병원 찾기 |
| `/pregnancy-guide`, `/pregnancy-guide/support` | 임신 가이드 · 지원 정책 |
| `/shop/**` | 베이비샵 (상품 · 카테고리 · 찜 · 장바구니 · 쿠폰 · 주문 · 결제 · 리뷰 · 문의) |
| `/my`, `/my/notifications` | 마이페이지 · 알림 |

<br>

## 🚀 시작하기

### 1. 사전 준비
- [Node.js](https://nodejs.org/) 20 이상
- 실행 중인 [backapp](https://github.com/kdt-Pororo/backapp) 서버 (기본 `http://localhost:10000`)
- 카카오 개발자 JavaScript 키 (병원 지도)

### 2. 저장소 클론
```bash
git clone https://github.com/kdt-Pororo/frontapp.git
cd frontapp
```

### 3. 패키지 설치
```bash
npm install
```

### 4. 환경 변수 설정
`.env.example`을 복사해 `.env.local`을 만들고 값을 채웁니다.
```bash
cp .env.example .env.local
```

| 구분 | 주요 변수 |
|---|---|
| Backend | `NEXT_PUBLIC_BACKEND_URL` (예: `http://localhost:10000`) |
| Map | `NEXT_PUBLIC_KAKAO_MAP_KEY` |

> 🔒 `.env.local`은 절대 커밋하지 마세요.

### 5. 개발 서버 실행
```bash
npm run dev
```

접속: http://localhost:3000
소셜 로그인을 사용하려면 backapp의 `FRONTEND_URL`이 이 주소와 같아야 합니다.

### 6. (선택) 프로덕션 빌드
```bash
npm run build
npm run start
```

<br>

## 🧪 테스트

```bash
node --test tests/facilities.test.mjs
npm run lint
```

병원 찾기 지도의 병원 데이터 병합 · 표시 로직 테스트가 포함되어 있습니다.

<br>

## 📚 관련 문서

| 문서 | 내용 |
|---|---|
| [backapp README](https://github.com/kdt-Pororo/backapp#readme) | 백엔드 API · AI 위험도 모델 |
| [TEAM_SETUP_NGROK_FIREBASE.md](https://github.com/kdt-Pororo/backapp/blob/main/TEAM_SETUP_NGROK_FIREBASE.md) | 소셜 로그인 · ngrok 세팅 가이드 |

<br>

## 🔗 관련 저장소

| 저장소 | 설명 |
|---|---|
| [backapp](https://github.com/kdt-Pororo/backapp) | FastAPI 백엔드 · AI 모델 |
| [frontapp](https://github.com/kdt-Pororo/frontapp) | 산모 · 보호자 웹 (현재 저장소) |
| [frontapp-doctor](https://github.com/kdt-Pororo/frontapp-doctor) | 의료진 웹 |
| [frontapp-admin](https://github.com/kdt-Pororo/frontapp-admin) | 관리자 웹 |
| [mobileapp](https://github.com/kdt-Pororo/mobileapp) | 산모 · 보호자 모바일 앱 |

<br>

## 👥 Team

| 이름 | 역할 | GitHub |
|---|---|---|
| **오승현** | **백엔드** — 회원 · 소셜 로그인(OAuth/JWT), 임신 정보 · 홈 화면, 캘린더, 산전 검진 기록, 임신 종료 처리, 산모 건강 위험도 예측 모델<br>**산모 웹** — 임신 등록 · 상세 화면, 온보딩, 마이페이지, 커뮤니티 화면, 베이비샵 상세 · 주문 화면<br>**의료진 웹** — 산모 관리 종료 처리, 예측 결과 안내 · 산모 메뉴 개선<br>**모바일** — 로그인 · 회원, 마이페이지, 임신 정보, 캘린더, 커뮤니티 화면, 앱 공통 레이아웃  | [@shoh03](https://github.com/shoh03) |
| **오준승** | **백엔드** — 병원 지도, 의료진 가입 · 로그인, 산모 연결 요청, 검진 기록 작성 · 열람 · 수정 이력, 방문 일정 · 알림, 조산 예측 모델, 위험도 예측 연동<br>**산모 웹** — 임신 상세 화면, 병원 찾기(지도), 마이페이지, 의료진 연결 화면<br>**의료진 웹** — 의료진 웹 전반 (온보딩 · 면허 제출, 대시보드, 산모 연결 · 상세, 검진 기록 작성 · 정정, 위험도, 방문 일정, 공유 기록 열람)<br>**관리자 웹** — 관리자 앱 초기 구성, 의료진 신청 검토 화면, 진료기록 접근 감사 화면<br>**모바일** — 병원 찾기(지도), 알림, 마이페이지 | [@jin05103-prog](https://github.com/jin05103-prog) |
| **박지호** | **백엔드** — 커뮤니티(게시글 · 댓글 · 신고), 관리자 페이지 · 계정, 면허증 위조 판별 AI 및 해당 AI 연동<br>**산모 웹** — 커뮤니티 (피드 · 게시글 · 댓글)<br>**관리자 웹** — 관리자 화면 전반 (레이아웃 · 대시보드 · 회원 · 신고 · 병원 · 베이비샵), 의료진 검토 · AI 위조 분석 화면<br>**모바일** — 커뮤니티 (게시글 · 작성 · 수정) | [@Bucheo](https://github.com/Bucheo) |
| **이시우** | **백엔드** — 메인 페이지, 증상 기록<br>**산모 웹** — 메인 페이지, 증상 기록 화면<br>**모바일** — 증상 기록, 하단 내비게이션 | [@2-si-u](https://github.com/2-si-u) |  
| **이예나** | **백엔드** — 베이비샵, 정부 지원 정책 수집<br>**산모 웹** — 베이비샵, 임신 가이드 · 지원 정책 화면<br>**모바일** — 베이비샵, 임신 가이드 · 지원 정책 | [@LEE0202020](https://github.com/LEE0202020) |

---

<p align="center">© 2026 kdt-Pororo. All rights reserved.</p>
