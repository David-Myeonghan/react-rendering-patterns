# Framework Comparison

Next.js vs Remix (React Router v7) vs Astro

## 핵심 비교

| 항목 | Next.js (App Router) | Remix / React Router v7 | Astro |
|------|---------------------|------------------------|-------|
| **기본 렌더링** | RSC + Streaming | SSR + Progressive Enhancement | Islands (정적 기본) |
| **JS 번들 (Hello World)** | ~85-100KB gzipped | ~50-70KB | **0KB** (인터랙션 없으면) |
| **Lighthouse 점수 (정적 사이트)** | 85~95 | 85~95 | **95~100** |
| **동적 데이터** | RSC + Server Actions | Loader/Action 패턴 | API 엔드포인트 + Island |
| **엔터프라이즈 점유율 (2026)** | **67%** | 18% | 15% (급성장) |
| **핵심 강점** | 풀스택 React, PPR | 웹 표준 기반, Progressive Enhancement | 콘텐츠 사이트 최고 성능 |
| **주요 약점** | 복잡도 높음, 벤더 의존 | RSC 미지원 | 복잡한 앱 구축 어려움 |

## 상세 비교

### Next.js (App Router)

**강점:**
- React Server Components 풀 지원
- PPR (Partial Prerendering) — 정적+동적 혼합
- Server Actions으로 API 보일러플레이트 제거
- Vercel 배포 최적화
- 가장 큰 생태계와 커뮤니티

**약점:**
- 학습 곡선 높음 (App Router, RSC, 캐싱 전략)
- Vercel 플랫폼 의존성
- 빌드 설정 복잡도

**적합한 경우:**
- 풀스택 React 앱
- SEO + 동적 데이터 + 인터랙션이 모두 필요
- 엔터프라이즈 규모 프로젝트

### Remix / React Router v7

**강점:**
- 웹 표준 기반 (fetch, FormData, Response)
- Progressive Enhancement 자동 지원
- 중첩 라우팅 + 병렬 데이터 로딩
- 에러 경계 자동 처리
- 프레임워크 종속성 낮음

**약점:**
- RSC 미지원
- PPR 같은 최신 렌더링 전략 없음
- Next.js 대비 작은 생태계

**적합한 경우:**
- 웹 표준을 중시하는 프로젝트
- Progressive Enhancement가 필수인 경우
- 에지 배포 최적화
- 폼 중심 앱

### Astro

**강점:**
- 기본 JS 0KB (Islands만 JS 전송)
- Lighthouse 95~100 달성 일반적
- 멀티 프레임워크 (React, Vue, Svelte 동시 사용)
- 콘텐츠 중심 사이트 최적화
- 2026.01 Cloudflare 인수로 엔터프라이즈 지원 강화

**약점:**
- 복잡한 인터랙션 앱 구축 어려움
- island 간 상태 공유 제한
- SPA 네비게이션 경험 부족

**적합한 경우:**
- 블로그, 문서, 마케팅 사이트
- 성능이 비즈니스 지표에 직접 영향
- 콘텐츠 우선, 인터랙션은 부분적

## 실전 사례

### Astro + React Islands
- 개발 기간: 3개월
- 평균 LCP: **0.6s**
- SEO 개선: 6개월 내 유기 트래픽 **35% 증가**
- 호스팅 비용: 월 10만 방문자 기준 **$0** (정적 호스팅)

### Next.js RSC 마이그레이션 (SaaS 분석 대시보드)
- 클라이언트 번들: **60% 감소**
- 인프라 비용: **25% 절감** (서버 렌더링 효율화)

### Shopify (Remix/Hydrogen → RSC)
- 체감 로딩 속도: **30% 개선**
