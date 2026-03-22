# React Rendering Patterns Guide

React 생태계에서 사용되는 **11가지 렌더링 패턴**을 동작 원리, 장단점, 구현 예제, 성능 벤치마크와 함께 정리한 종합 가이드입니다.

## Patterns

| # | 패턴 | 렌더링 시점 | 핵심 | 문서 |
|---|------|-----------|------|------|
| 1 | **CSR** | 클라이언트 | 브라우저에서 JS로 렌더링 (전통적 SPA) | [상세](patterns/01-csr.md) |
| 2 | **SSR** | 요청 시 서버 | 매 요청마다 서버에서 HTML 생성 + hydration | [상세](patterns/02-ssr.md) |
| 3 | **SSG** | 빌드 타임 | 빌드 타임에 정적 HTML 미리 생성 | [상세](patterns/03-ssg.md) |
| 4 | **ISR** | 빌드 + 주기적 | SSG + 주기적 백그라운드 재생성 | [상세](patterns/04-isr.md) |
| 5 | **Streaming SSR** | 요청 시 점진적 | 준비된 부분부터 청크 단위로 점진 전송 | [상세](patterns/05-streaming-ssr.md) |
| 6 | **RSC** | 서버 전용 | 서버 전용 컴포넌트, JS 번들에 미포함 | [상세](patterns/06-rsc.md) |
| 7 | **Server Actions** | 서버 RPC | `"use server"`로 API 없이 서버 함수 호출 | [상세](patterns/07-server-actions.md) |
| 8 | **PPR** | 정적+동적 혼합 | 한 페이지 내 정적 셸(CDN) + 동적 스트림 | [상세](patterns/08-ppr.md) |
| 9 | **Selective Hydration** | 우선순위별 | Suspense 기반 우선순위별 부분 hydration | [상세](patterns/09-selective-hydration.md) |
| 10 | **Islands** | 정적+부분 hydration | 정적 HTML + 인터랙티브 "섬"만 hydration | [상세](patterns/10-islands-architecture.md) |
| 11 | **Resumability** | 서버 상태 이어받기 | hydration 없이 서버 상태 resume (Qwik) | [상세](patterns/11-resumability.md) |

## Comparison

| 패턴 | SEO | 초기 로딩 | 데이터 최신성 | JS 번들 | 서버 필요 |
|------|-----|----------|-------------|---------|---------|
| CSR | ✗ | 느림 | 실시간 | 큼 | ✗ |
| SSR | ✓ | 보통 | 실시간 | 보통 | ✓ |
| SSG | ✓ | 가장 빠름 | 빌드 시점 | 보통 | ✗ |
| ISR | ✓ | 빠름 | 주기적 | 보통 | ✓ |
| Streaming SSR | ✓ | 빠름 | 실시간 | 보통 | ✓ |
| RSC | ✓ | 빠름 | 실시간 | 작음 | ✓ |
| PPR | ✓ | 가장 빠름 | 혼합 | 작음 | ✓ |
| Islands | ✓ | 빠름 | 혼합 | 최소 | ✗/✓ |

더 자세한 비교 분석:
- [성능 벤치마크](comparison/benchmarks.md)
- [프레임워크 비교 (Next.js vs Remix vs Astro)](comparison/frameworks.md)
- [의사결정 가이드](comparison/decision-guide.md)
- [렌더링 진화 타임라인](timeline.md)

## Decision Flowchart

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

## 2026 Recommended Strategy

1. **기본 선택**: React Server Components + Streaming (Next.js App Router)
2. **정적 콘텐츠 우선**: SSG → 필요 시 ISR로 전환
3. **성능 극대화**: PPR (안정화 시) 또는 Islands Architecture (Astro + React)
4. **인터랙션 중심 앱**: CSR (Vite) 또는 하이브리드 (RSC 레이아웃 + Client Component leaf)
5. **`"use client"`는 말단으로**: 레이아웃/컨테이너는 서버, 버튼/폼/드롭다운만 클라이언트

## Sources

- [Next.js Rendering Strategies: CSR vs SSR vs SSG vs ISR (Complete Guide)](https://dev.to/rayan2228/nextjs-rendering-strategies-csr-vs-ssr-vs-ssg-vs-isr-complete-guide-26j4)
- [The React Rendering Landscape in 2025](https://sparkbox.com/foundry/the_react_rendering_landcape_in_2025)
- [SSR vs SSG vs ISR vs PPR: Rendering 2026](https://www.pkgpulse.com/blog/ssr-vs-ssg-vs-isr-vs-ppr-rendering-2026)
- [React Stack Patterns (patterns.dev)](https://www.patterns.dev/react/react-2026/)
- [React Server Components in Production 2026](https://www.growin.com/blog/react-server-components/)
- [React Server Components Streaming Performance Guide 2026](https://www.sitepoint.com/react-server-components-streaming-performance-2026/)
- [Server Components - React Official Docs](https://react.dev/reference/rsc/server-components)
- [Making Sense of React Server Components](https://www.joshwcomeau.com/react/server-components/)
- [Next.js Partial Prerendering Official Docs](https://nextjs.org/docs/15/app/getting-started/partial-prerendering)
- [Partial Prerendering - Vercel Blog](https://vercel.com/blog/partial-prerendering-with-next-js-creating-a-new-default-rendering-model)
- [Islands Architecture - Astro Docs](https://docs.astro.build/en/concepts/islands/)
- [Islands Architecture - patterns.dev](https://www.patterns.dev/vanilla/islands-architecture/)
- [How to Choose the Best Rendering Strategy - Vercel](https://vercel.com/blog/how-to-choose-the-best-rendering-strategy-for-your-app)
- [CSR vs SSR vs SSG vs ISR: Best Rendering Method in 2026](https://hashbyt.com/blog/csr-vs-ssr-vs-ssg-vs-isr)
- [React 2026: Why the All-Client SPA Is Becoming Legacy Code](https://dev.to/pritampatil/react-2026-why-the-all-client-spa-is-becoming-legacy-code-3d8e)
- [React Server Components vs Client Components Performance](https://snapitsoftware.com/blog/react-server-components-performance/)
- [Edge vs SSR vs SSG: Real Performance Numbers](https://medium.com/better-dev-nextjs-react/edge-vs-ssr-vs-ssg-2025-performance-benchmarks-ttfb-data-meta-description-7b508c572b5f)
- [Next.js vs Remix vs Astro: Framework Comparison 2026](https://adminlte.io/blog/nextjs-vs-remix-vs-astro/)
- [Selective Hydration - patterns.dev](https://www.patterns.dev/react/react-selective-hydration/)
