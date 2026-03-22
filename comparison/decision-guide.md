# Decision Guide

프로젝트 유형별 렌더링 전략 선택 가이드

## 의사결정 플로우차트

```
프로젝트 시작
    │
    ├─ 콘텐츠 중심? (블로그, 문서, 마케팅)
    │   ├─ 인터랙션 거의 없음 → Astro (Islands)
    │   ├─ 일부 인터랙션 → Astro + React Islands
    │   └─ 상당한 인터랙션 → Next.js (RSC + SSG/ISR)
    │
    ├─ 이커머스/동적 콘텐츠?
    │   ├─ SEO 중요 + 실시간 데이터 → Next.js (SSR/RSC + Streaming)
    │   ├─ SEO 중요 + 주기적 업데이트 → Next.js (ISR or PPR)
    │   └─ SEO 덜 중요 → CSR (Vite) or Remix
    │
    ├─ 대시보드/관리자 패널?
    │   ├─ 실시간 데이터 + 복잡한 인터랙션 → CSR (Vite + React)
    │   └─ 레이아웃 정적 + 데이터 동적 → Next.js (RSC 레이아웃 + Client leaf)
    │
    └─ 웹 표준/Progressive Enhancement 우선?
        └─ Remix / React Router v7
```

## 시나리오별 권장 전략

### 블로그 / 문서 사이트

| 우선순위 | 전략 | 이유 |
|---------|------|------|
| 1순위 | Astro + React Islands | JS 0KB 기본, 최고 성능 |
| 2순위 | Next.js SSG | 이미 Next.js를 사용 중이라면 |
| 3순위 | Gatsby | 기존 프로젝트 유지보수 |

### 이커머스

| 우선순위 | 전략 | 이유 |
|---------|------|------|
| 1순위 | Next.js PPR | 정적 셸(CDN) + 동적 가격/재고 스트리밍 |
| 2순위 | Next.js ISR | PPR이 프로덕션 준비 안 됐을 때 |
| 3순위 | Next.js SSR + Streaming | 모든 콘텐츠가 동적인 경우 |

### SaaS 대시보드

| 우선순위 | 전략 | 이유 |
|---------|------|------|
| 1순위 | Next.js RSC + Client leaf | 레이아웃 서버, 차트/인터랙션 클라이언트 |
| 2순위 | Vite CSR | 단순하고 SEO 불필요한 경우 |
| 3순위 | Remix | 폼 중심 관리 도구 |

### 실시간 협업 앱 (채팅, 에디터)

| 우선순위 | 전략 | 이유 |
|---------|------|------|
| 1순위 | Vite CSR | 전체가 인터랙티브, SSR 이점 없음 |
| 2순위 | Next.js (CSR mode) | 인프라 통합이 필요한 경우 |

### 마케팅 / 랜딩 페이지

| 우선순위 | 전략 | 이유 |
|---------|------|------|
| 1순위 | Astro (순수 정적) | JS 0KB, 최고 성능 |
| 2순위 | Next.js SSG | A/B 테스트 등 동적 요소 필요 시 |

## 2026년 권장 전략 요약

1. **기본 선택**: React Server Components + Streaming (Next.js App Router)
2. **정적 콘텐츠 우선**: SSG → 필요 시 ISR로 전환
3. **성능 극대화**: PPR (안정화 시) 또는 Islands Architecture (Astro + React)
4. **인터랙션 중심 앱**: CSR (Vite) 또는 하이브리드 (RSC 레이아웃 + Client Component leaf)
5. **`"use client"`는 말단으로**: 레이아웃/컨테이너는 서버, 버튼/폼/드롭다운만 클라이언트

## 렌더링 전략 혼합 (하이브리드)

실제 프로덕션에서는 한 가지 전략만 사용하는 것이 아니라 **페이지별로 최적의 전략을 혼합**합니다:

```
my-app/
├─ / (홈)              → SSG + ISR (콘텐츠 + 주기적 갱신)
├─ /blog/*             → SSG (정적 콘텐츠)
├─ /products/*         → PPR (정적 셸 + 동적 가격)
├─ /dashboard          → RSC + Streaming (실시간 데이터)
├─ /editor             → CSR (복잡한 인터랙션)
└─ /api/*              → Server Actions / Route Handlers
```
