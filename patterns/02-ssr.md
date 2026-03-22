# 2. SSR (Server-Side Rendering)

서버 사이드 렌더링

## 동작 원리

- 매 요청마다 서버에서 React 컴포넌트를 HTML로 렌더링
- 완성된 HTML을 클라이언트에 전송 → 브라우저가 hydration 수행
- Hydration: 서버가 보낸 HTML에 이벤트 핸들러를 연결하여 인터랙티브하게 만드는 과정

```
[브라우저] ── 요청 ──→ [서버]
                        │
                        ├─ 데이터 fetch
                        ├─ React → HTML 렌더링
                        └─ 완성된 HTML 응답
                              │
[브라우저] ←── HTML ──────────┘
    │
    ├─ HTML 즉시 표시 (FCP)
    ├─ JS 다운로드
    └─ Hydration (이벤트 연결 → TTI)
```

## 장점

- SEO 우수 (완성된 HTML 제공)
- 빠른 FCP (사용자가 콘텐츠를 바로 볼 수 있음)
- 항상 최신 데이터 제공

## 단점

- 서버 부하 증가 (매 요청마다 렌더링)
- TTFB 증가 (서버 처리 시간)
- Hydration 전까지 인터랙션 불가 (TTI 지연)

## 적합한 사용 사례

- SEO가 중요한 동적 콘텐츠 (뉴스, 이커머스 상품 페이지)
- 사용자별 맞춤 콘텐츠
- 소셜 미디어 공유가 중요한 페이지

## 구현 예제 (Next.js App Router)

```tsx
// app/products/[id]/page.tsx
// dynamic = 'force-dynamic' → 매 요청마다 서버 렌더링 (SSR)
export const dynamic = 'force-dynamic'

export default async function ProductPage({ params }: { params: { id: string } }) {
  // 서버에서 실행 — 매 요청마다 최신 데이터
  const product = await fetch(`https://api.example.com/products/${params.id}`, {
    cache: 'no-store'  // 캐시하지 않음 = SSR
  }).then(res => res.json())

  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.price}원</p>
    </main>
  )
}
```

## Pages Router 방식 (레거시)

```tsx
// pages/products/[id].tsx
export async function getServerSideProps({ params }) {
  const product = await fetch(`https://api.example.com/products/${params.id}`)
  return { props: { product: await product.json() } }
}

export default function ProductPage({ product }) {
  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.price}원</p>
    </main>
  )
}
```
