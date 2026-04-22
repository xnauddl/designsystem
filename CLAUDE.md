# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

갤러리 작품 온라인 판매 반응형 웹사이트. 미술 작품 구매 고객을 대상으로 한 PC/태블릿/모바일 지원 플랫폼.

**현재 상태**: Phase 1 진입 전 (계획 단계). `portfolio/계획서.md`에 전체 사양 정의.

## Tech Stack

- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS — CSS 변수(`--color-*`) + Tailwind `theme.extend` 연동
- **CMS**: Sanity.io (작품/작가 콘텐츠 + Studio 내장)
- **결제**: Stripe Checkout / Payment Intent API
- **상태관리**: Zustand (장바구니 등 클라이언트 상태)
- **배포**: Vercel

## Commands

프로젝트 셋업 후 사용할 표준 명령어:

```bash
npm run dev          # 개발 서버 (Next.js)
npm run build        # 프로덕션 빌드
npm run lint         # ESLint
npm run type-check   # tsc --noEmit

# Sanity Studio
npm run sanity:dev   # Sanity Studio 로컬 실행
npm run sanity:deploy # Studio 배포
```

## Architecture

### Routing (App Router)
```
/                    홈 (히어로 + 추천 작품)
/gallery             작품 목록 (필터/정렬/무한스크롤)
/gallery/[slug]      작품 상세 (이미지 뷰어, 장바구니 담기)
/artists             작가 목록
/artists/[slug]      작가 소개 + 작품 목록
/cart                장바구니 (Zustand)
/checkout            Stripe Checkout 리다이렉트
/checkout/success    결제 완료
/admin               Sanity Studio embed (또는 별도)
```

### Data Flow
Sanity CMS → Next.js Server Components (GROQ 쿼리) → 페이지 렌더링  
장바구니는 Zustand로 클라이언트 상태 관리, 결제 시 Stripe로 전달

### Sanity Schema 핵심 모델
- **`artwork`**: title, slug, artist(ref), images[], category, medium, dimensions, year, price, inStock, description(block)
- **`artist`**: name, slug, photo, bio(block), sns

## Design System

Figma Variables ↔ CSS 변수 ↔ Tailwind 단방향 동기화 구조.  
Figma 파일: `https://www.figma.com/design/2cUwX1TRayDwvFtchle4lb/`

### Token 구조 (2-tier)
- **Foundation** (`🎨`): 원시값. `color/neutral/*`, `color/error/*` 등 + typography, spacing, borderRadius
- **Semantic** (`🌗`): Foundation 참조. `color/bg/*`, `color/text/*`, `color/border/*`, `color/interactive/*`, `color/feedback/*`

### CSS 변수 → Tailwind 연결 패턴
```css
/* app/globals.css */
:root {
  --color-bg-primary: #F9F8F6;
  --color-text-primary: #1A1A1A;
}
```
```ts
// tailwind.config.ts
theme: { extend: { colors: { bg: { primary: 'var(--color-bg-primary)' } } } }
```

### Fonts
- 제목: **Cormorant Garamond** (세리프, weight 300/400)
- 본문: **DM Sans** (산세리프, weight 400/500/600)

### 반응형 중단점
| 뷰포트 | 컬럼 | 거터 | 마진 |
|--------|------|------|------|
| mobile < 400px | 4 | 16px | 24px |
| tablet 400–1024px | 8 | 24px | 48px |
| desktop > 1024px | 12 | 32px | 80px |

### 컴포넌트 핵심 Variants
- **Button**: `variant(primary|secondary|ghost|danger)` × `size(sm|md|lg)` × `state(default|hover|active|disabled|loading)` × `icon(none|left|right|only)`
- **ArtworkCard**: `size(sm|md|lg)` × `state(default|hover|sold-out)` × `badge(none|new|sale)`
- **Input**: `variant(default|error|success|disabled)` × `size(sm|md)`

## Development Phases

| Phase | 내용 |
|-------|------|
| 1 | Next.js + Tailwind + Sanity 셋업 |
| 2 | 갤러리 목록 / 상세 페이지 |
| 3 | 작가 소개 페이지 |
| 4 | 장바구니 + Stripe 결제 |
| 5 | Sanity Studio 관리자 대시보드 |
| 6 | SNS 메타태그 / OG / SEO |
| 7 | 반응형 QA + 성능 최적화 + Vercel 배포 |

## Pending Decisions

- Obsidian / 도메인 미확정
- 포인트 컬러 (`color/accent/*`) 미확정
- SNS 로그인 및 비회원 구매 정책
- Stripe webhook → Sanity 재고 자동 차감 로직
- 다국어(한/영) 지원 여부
