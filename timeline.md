# Rendering Evolution Timeline

React 렌더링 패턴 진화 타임라인

## 연도별 주요 변화

```
2013  React 탄생 → CSR (SPA) 시대
  │
2016  Next.js 등장 → SSR/SSG 대중화
  │
2020  Next.js ISR 도입 → 정적+동적 하이브리드
  │
2022  React 18 → Streaming SSR, Selective Hydration, Suspense
  │      Astro 1.0 → Islands Architecture 대중화
  │
2023  Next.js 13 App Router → React Server Components 프로덕션
  │
2024  Next.js 14 → PPR 실험적 도입
  │      React 19 RC → Server Actions 안정화
  │
2025  Next.js 15 → PPR 안정화 진행 중
  │      Cloudflare가 Astro 인수 (2026.01)
  │
2026  Next.js 16 → PPR 기본값화
       하이브리드 렌더링이 업계 표준
```

## 패러다임 전환

### 1세대: Client-Side Rendering (2013~2016)

- React, Angular, Vue로 SPA 구축
- 모든 렌더링을 브라우저에서 수행
- SEO 문제, 초기 로딩 느림

### 2세대: Server-Side Rendering (2016~2020)

- Next.js, Nuxt.js, Gatsby 등장
- SSR/SSG로 SEO와 초기 로딩 해결
- Hydration 오버헤드 문제 대두

### 3세대: Hybrid Rendering (2020~2023)

- ISR로 정적+동적 하이브리드
- Streaming SSR로 점진적 전송
- Islands Architecture로 선택적 hydration
- React 18의 Concurrent Features

### 4세대: Server-First (2023~현재)

- React Server Components가 기본
- Server Actions로 API 보일러플레이트 제거
- PPR로 정적/동적 자동 분리
- `"use client"`는 예외적으로만 사용
- 번들 사이즈 최소화가 핵심 가치

## 핵심 인사이트

> "2026년에 All-Client SPA는 레거시 코드가 되어가고 있다."

- 서버 퍼스트 렌더링이 새로운 기본값
- 하이브리드 접근이 업계 표준
- 프레임워크가 렌더링 최적화를 자동으로 처리하는 방향으로 진화
- 개발자는 "어디서 렌더링할지"보다 "무엇을 렌더링할지"에 집중
