# 8. PPR (Partial Prerendering)

부분 사전 렌더링

## 동작 원리

- 하나의 라우트 안에서 **정적 부분과 동적 부분을 분리**
- 정적 셸은 빌드 타임에 생성하여 CDN 엣지 캐시에서 제공
- 동적 부분은 `<Suspense>` 경계 안에서 요청 시 스트리밍
- **단일 HTTP 요청**으로 정적 셸 + 동적 스트림 모두 전달

```
[빌드 타임]
페이지 분석 → 정적 셸 생성 → CDN 엣지 캐시에 배포

[요청 시]
브라우저 → CDN 엣지
    │
    ├─ 정적 셸 즉시 반환 (TTFB ~40-90ms)
    │   ├─ 레이아웃, 네비게이션, 정적 콘텐츠
    │   └─ Suspense fallback (스켈레톤 UI)
    │
    └─ 동적 홀 스트리밍 (같은 HTTP 요청)
        ├─ 실시간 가격
        ├─ 사용자별 추천
        └─ 장바구니 상태
```

## 성능 효과

| 방식 | TTFB |
|------|------|
| 기존 SSR | 350~550ms (모든 데이터 fetch 후 응답) |
| **PPR** | **40~90ms** (정적 셸은 엣지에서 즉시, 데이터는 이후 스트림) |

## 장점

- SSG 수준의 초기 로딩 + SSR의 동적 데이터
- 한 페이지 내에서 정적/동적 최적 전략을 자동 분리
- CDN 엣지 캐시 최대 활용

## 단점

- Next.js 15 기준 아직 실험적(experimental) 기능 (Next.js 16에서 기본값)
- Suspense 경계 설계가 중요 (스켈레톤 UI 매칭 필요)

## 적합한 사용 사례

- 이커머스 상품 페이지 (정적 레이아웃 + 동적 가격/재고)
- 개인화된 콘텐츠가 일부 섹션에만 있는 페이지
- 성능이 비즈니스에 직접 영향을 주는 사이트

## 구현 예제 (Next.js 15 App Router)

### Step 1: next.config.ts에서 PPR 활성화

```ts
// next.config.ts
const nextConfig = {
  experimental: {
    ppr: 'incremental'  // 페이지별 점진적 활성화
  }
}
export default nextConfig
```

### Step 2: 페이지에서 정적 셸 + 동적 홀 정의

```tsx
// app/product/[id]/page.tsx
import { Suspense } from 'react'
import { ProductInfo } from './ProductInfo'
import { DynamicPrice } from './DynamicPrice'
import { UserRecommendations } from './UserRecommendations'

export const experimental_ppr = true  // 이 페이지에 PPR 활성화

export default function ProductPage({ params }: { params: { id: string } }) {
  return (
    <main>
      {/* 정적 셸 — 빌드 타임에 생성, CDN 엣지 캐시 */}
      <h1>상품 상세</h1>
      <ProductInfo id={params.id} />  {/* 정적 데이터 */}
      <nav>카테고리 | 리뷰 | 문의</nav>

      {/* 동적 홀 — 요청 시 서버에서 스트리밍 */}
      <Suspense fallback={<div className="h-8 animate-pulse bg-gray-200" />}>
        <DynamicPrice id={params.id} />  {/* 실시간 가격 */}
      </Suspense>

      <Suspense fallback={<RecommendationSkeleton />}>
        <UserRecommendations />  {/* 사용자별 맞춤 추천 */}
      </Suspense>
    </main>
  )
}
```

### 동적 컴포넌트 예제

```tsx
// app/product/[id]/DynamicPrice.tsx
import { cookies } from 'next/headers'  // 동적 함수 사용 → 자동으로 동적 영역

export async function DynamicPrice({ id }: { id: string }) {
  const region = (await cookies()).get('region')?.value ?? 'KR'
  const price = await fetch(`https://api.example.com/price/${id}?region=${region}`, {
    cache: 'no-store'
  }).then(r => r.json())

  return <p className="text-2xl font-bold">{price.amount}원</p>
}
```

### 동적 영역을 만드는 함수들

다음 함수를 사용하면 해당 컴포넌트가 자동으로 동적 영역이 됩니다:

- `cookies()` — 쿠키 읽기
- `headers()` — 요청 헤더 읽기
- `searchParams` — URL 쿼리 파라미터
- `fetch(..., { cache: 'no-store' })` — 캐시 미사용 fetch
