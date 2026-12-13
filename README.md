# 개인 포트폴리오 웹사이트 (Notion CMS 기반)

Notion을 CMS로 활용하여 프로젝트 경험과 기술 역량을 보여주는 개인 포트폴리오 사이트입니다.
Notion DB에 GitHub URL만 추가하면 Claude AI가 저장소를 분석해 프로젝트 속성과 본문을 자동으로 채워줍니다.
API 키는 브라우저 UI에서 직접 입력하며(BYO Key), 서버 환경변수나 별도 인프라 없이 Vercel Hobby 플랜에 바로 배포할 수 있습니다.

🔗 **배포 사이트**: [https://notion-autofolio.vercel.app](https://notion-autofolio.vercel.app)

![Lighthouse Performance](https://img.shields.io/badge/Performance-96-brightgreen) ![Lighthouse Accessibility](https://img.shields.io/badge/Accessibility-100-brightgreen) ![Lighthouse Best Practices](https://img.shields.io/badge/Best%20Practices-100-brightgreen) ![Lighthouse SEO](https://img.shields.io/badge/SEO-100-brightgreen)

## 기술 스택

| 구분 | 기술 |
|:---|:---|
| Framework | Next.js 16 (App Router, Turbopack), React 19, TypeScript |
| CMS | Notion API (`@notionhq/client` v5 + REST 직접 호출) |
| Styling | Tailwind CSS v4, shadcn/ui (radix-nova), `next-themes` |
| Icons | Lucide React, React Icons |
| AI / 자동화 | Claude (`@anthropic-ai/sdk`, `claude-sonnet-4-6`), GitHub REST API, `tsx` |
| 기타 | `react-hook-form`, `sonner`(토스트), `date-fns`, `usehooks-ts` |
| Deployment | Vercel (Hobby, 환경변수 불필요) |

## 주요 기능

- **Welcome 랜딩 페이지**: 포트폴리오 카드 9개가 원형으로 회전하는 시작 화면
- **BYO Key 온보딩 (`/setup`)**: Notion·Claude·GitHub 3개 카드별로 키를 즉시 검증하고, 성공 시 httpOnly 쿠키에 저장
  - 3개 검증 진행 상태를 보여주는 아크 트래커와, 모두 완료 시 "계속하기" 버튼으로 이어지는 컨버전스 애니메이션
  - 프로바이더별 키 발급 가이드 페이지(`/setup/guide/*`)와 "왜 API Key가 필요한가요?" 설명 페이지(`/setup/why`)
- **개발자 프로필 위저드 (`/admin`)**: 기본 정보 → 기술 스택 2단계 입력, 홈 화면에 즉시 반영. 로그인 후에는 헤더의 이름을 눌러 Sheet에서 수정 가능
- **GitHub → Notion 자동 채우기**: 헤더 새로고침 버튼 클릭 시 대기 중인 페이지를 1건씩 폴링 처리하며, 단계별(GitHub 수집 → Claude 분석 → Notion 저장) 진행률 바와 완료 목록 표시
- **프로젝트 목록**: 기술 스택 필터 + 키워드 검색(URL 파라미터 기반, 새로고침·공유 시 상태 유지)
- **프로젝트 상세**: Notion 블록을 재귀 렌더링(heading·paragraph·list·code·quote·divider 등), 페이지네이션·중첩 블록 지원
- **다크/라이트 모드 및 반응형 레이아웃**, 프로젝트별 동적 타이틀·OG 메타데이터

## 시작하기

### 1. 의존성 설치

```bash
npm install
```

### 2. 개발 서버 실행

```bash
npm run dev
```

[http://localhost:3000](http://localhost:3000)에 접속하면 쿠키가 없는 경우 `/welcome`으로 자동 이동합니다.

### 3. 온보딩 흐름

1. **`/welcome`** — 랜딩 화면에서 "시작하기" 클릭
2. **`/setup`** — Notion(API Key·DB ID), Claude(Anthropic API Key), GitHub(Token) 카드를 각각 검증
3. **`/admin`** — 개발자 이름·역할·기술 스택 입력
4. **`/`** — 포트폴리오 홈으로 이동

> 모든 키는 httpOnly 쿠키(30일)에만 저장되며 서버 환경변수는 필요하지 않습니다.
> `proxy.ts`가 쿠키 상태에 따라 위 순서를 강제합니다(아래 [온보딩 가드](#온보딩-가드-proxyts) 참고).

### 4. Notion 데이터베이스 준비

Notion DB는 다음 속성으로 구성합니다. 상세 가이드는 `/setup/guide/notion`에서 확인할 수 있습니다.

| 속성 | 타입 | 설명 |
|:---|:---|:---|
| Title | title | 프로젝트명 |
| Description | text | 한 줄 요약 |
| Category | select | Personal / Team / Company |
| Tech Stack | multi_select | 사용 기술 |
| Period | date | 개발 기간 |
| Status | select | 진행중 / 완료 / 유지보수 |
| Github | url | 저장소 링크 |
| Demo | url | 라이브 데모 링크 |

### 5. 프로젝트 자동 채우기

Notion DB에 `Github` URL만 입력한 행을 추가한 뒤 헤더의 새로고침 버튼을 누르면 Claude가 나머지 속성과 본문을 채웁니다.

로컬 CLI로도 실행할 수 있습니다.

```bash
# .env.local 설정 (로컬 CLI 전용, 배포에는 불필요)
cp .env.local.example .env.local
# NOTION_API_KEY, NOTION_DATABASE_ID 외에 ANTHROPIC_API_KEY(필수), GITHUB_TOKEN(선택)을 직접 추가하세요

npm run fill-notion                                          # 대기 중인 모든 페이지 처리
npm run fill-notion -- --url https://github.com/owner/repo  # 단일 URL 모드
```

## 명령어

```bash
npm run dev          # 개발 서버 (http://localhost:3000)
npm run build        # 프로덕션 빌드
npm start            # 프로덕션 서버 실행
npm run lint         # ESLint 검사
npm run check        # TypeScript 타입 검사 (tsc --noEmit)
npm run fill-notion  # GitHub URL → Notion DB 자동 채우기 (로컬 CLI)
```

## 아키텍처

### 라우트

| 경로 | 설명 |
|:---|:---|
| `/welcome` | 랜딩 페이지 (공개) |
| `/setup`, `/setup/why`, `/setup/guide/{notion,claude,github}` | API 키 입력 및 안내 (공개) |
| `/admin` | 개발자 프로필 위저드 |
| `/` | 홈 (Hero + 최근 프로젝트 3개 + About 프리뷰) |
| `/projects` | 프로젝트 목록 (`?tech=`, `?q=`) |
| `/projects/[id]` | 프로젝트 상세 |

### API 라우트

| 경로 | 메서드 | 설명 |
|:---|:---|:---|
| `/api/auth/validate` | POST | provider(`notion`/`claude`/`github`)별 키 검증 후 해당 쿠키만 설정 |
| `/api/auth/logout` | POST | 인증·프로필 쿠키 5개 일괄 만료 |
| `/api/profile` | GET / POST | 개발자 프로필 조회·저장(`developer-profile` 쿠키) |
| `/api/update-projects` | GET / POST | 대기 페이지 수 조회 / 대기 페이지 1건 AI 채우기 (`maxDuration = 60`) |

### 온보딩 가드 (`proxy.ts`)

Next.js 16에서 `middleware.ts`가 `proxy.ts`로 변경되었습니다. 쿠키 상태에 따라 다음과 같이 분기합니다.

- `notion-api-key` 없음 → `/welcome`으로 리다이렉트 (공개 경로 제외)
- `notion-api-key` 있음 + `developer-profile` 없음 → `/admin`으로 리다이렉트 (`/api/*` 제외)
- 두 쿠키 모두 있음 + `/welcome`·`/setup`·`/admin` 접근 → `/`로 리다이렉트

### 쿠키

| 쿠키 | 용도 |
|:---|:---|
| `notion-api-key`, `notion-db-id` | Notion 조회 |
| `anthropic-api-key` | AI 분석 |
| `github-token` | GitHub API 호출, 프로필 URL 취득 |
| `developer-profile` | 개발자 프로필(JSON) |

모두 `httpOnly`, `sameSite=lax`, 프로덕션에서 `secure`, 유효기간 30일입니다. `cookies()` 호출로 모든 페이지가 동적 렌더링되므로 항상 최신 Notion 데이터가 반영됩니다.

### AI 채우기 파이프라인

```
GitHub 수집 (메타데이터·README·언어·파일 트리·소스 코드)
  → Claude 분석 (Tool use로 JSON 스키마 강제, 429 지수 백오프)
  → Notion 속성 업데이트 → 본문 블록 append (100개 단위 청킹)
```

- Vercel Hobby의 60초 제한 때문에 **1 요청 = 1 프로젝트** 폴링 방식으로 처리하고, Notion 자체를 상태 저장소로 사용합니다(Title이 채워지면 대기 목록에서 제외).
- `lib/fill-notion/`은 키를 파라미터로 받습니다. 배포 환경에서는 `tokenBudget: 5_000`, `maxTokens: 4_096`으로 축소하고, 로컬 CLI는 기본값(20,000 / 8,192)을 사용합니다.

### Notion API 주의사항

- SDK v5에서 `databases.query`가 제거되어 `getProjects()`는 `/v1/databases/{id}/query`를 `fetch`로 직접 호출합니다.
- `has_children` 블록은 재귀 조회하며 rate limit(3 req/sec)에 맞춰 350ms 간격을 둡니다. 100개 초과 블록은 `start_cursor` 페이지네이션으로 처리합니다.
- Notion 아바타(`avatar_url`)는 수 시간 후 만료되는 Pre-signed URL이라 쿠키에 저장하지 않고 매 요청마다 가져옵니다.

## 프로젝트 구조

```
app/
├── layout.tsx                    # 루트: ThemeProvider + Toaster
├── opengraph-image.tsx           # OG 이미지 (CDN 캐시)
├── setup/                        # API 키 온보딩 (공개)
│   ├── page.tsx                  # 3개 provider 카드 + 아크 트래커
│   ├── why/page.tsx              # 왜 API Key가 필요한가요?
│   └── guide/{notion,claude,github}/page.tsx
├── (main)/                       # 포트폴리오 (Header + Footer)
│   ├── layout.tsx                # DeveloperProfileProvider, 아바타·GitHub URL 주입
│   ├── page.tsx                  # 홈
│   └── projects/{page.tsx,[id]/page.tsx}
├── (onboarding)/                 # Header·Footer 없는 온보딩
│   ├── layout.tsx
│   ├── welcome/page.tsx          # 회전 카드 랜딩
│   └── admin/page.tsx            # 프로필 위저드
└── api/{auth/validate,auth/logout,profile,update-projects}/route.ts

components/
├── ui/                           # shadcn/ui
├── layout/                       # Header, Footer, Container
├── shared/                       # PageHeader, EmptyState, ThemeToggle, UpdateProjectsButton
├── home/                         # HeroSection, CodeEditorPanel, ProfileAvatar, AboutPreview, AnimatedProjectsSection
├── projects/                     # ProjectCard, ProjectFilters, ProjectSearchBar
├── notion/BlockRenderer.tsx      # Notion 블록 → JSX 재귀 렌더링
├── setup/                        # ApiKeyCard, VerificationArcTracker, FlyingDocumentIcon, GuideStep
└── admin/                        # ProfileWizard, ProfileForm, BasicInfoFields, SkillsFields, TagInput

hooks/                            # useProfileFields, useSaveProfile
contexts/DeveloperProfileContext.tsx  # profile, avatarUrl, githubUrl 제공
lib/
├── notion.ts                     # Notion 조회 (per-request Client, apiKey 파라미터)
├── fill-notion/                  # github.ts, ai-analyzer.ts, notion-updater.ts (배포 번들 포함)
├── date.ts, utils.ts
types/                            # notion.ts, profile.ts, index.ts
scripts/github-to-notion.ts       # 로컬 전용 CLI (tsconfig exclude로 빌드 제외)
proxy.ts                          # 온보딩 가드
docs/                             # PRD.md, ROADMAP.md
public/                           # robots.txt, 아바타 폴백, 가이드 스크린샷(guide/)
```

## Vercel 배포

현재 배포 주소: [https://notion-autofolio.vercel.app](https://notion-autofolio.vercel.app)

환경변수 설정 없이 바로 배포할 수 있습니다. API 키는 배포 후 온보딩에서 입력합니다.

1. [vercel.com](https://vercel.com)에서 GitHub 저장소를 Import
2. 빌드 설정은 Next.js 자동 감지 — 수정 불필요
3. **환경변수 등록 없이** 배포

> `ANTHROPIC_API_KEY` 등을 Vercel 환경변수에 등록하지 마세요. 앱은 쿠키로만 키를 읽습니다.
> `NEXT_PUBLIC_` 접두사도 사용하지 마세요(클라이언트 번들에 노출됩니다).

## 문서

- [PRD (제품 요구사항 문서)](./docs/PRD.md)
- [개발 로드맵](./docs/ROADMAP.md)
