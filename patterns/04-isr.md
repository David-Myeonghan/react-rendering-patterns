# 4. ISR (Incremental Static Regeneration)

점진적 정적 재생성

## 동작 원리

- SSG처럼 빌드 타임에 정적 페이지 생성
- 설정된 `revalidate` 시간(초) 이후 요청이 들어오면 백그라운드에서 페이지 재생성
- 새로 생성된 페이지가 기존 캐시를 대체 (stale-while-revalidate 패턴)

```
[빌드 타임] → 정적 HTML 생성 → CDN 배포

[요청 시 — revalidate 전]
브라우저 → CDN → 캐시된 HTML 즉시 반환

[요청 시 — revalidate 후]
브라우저 → CDN → 캐시된 HTML 즉시 반환 (stale)
                    │
                    └─ 백그라운드에서 서버가 새 HTML 생성
                       → 캐시 교체 (다음 요청부터 새 버전)
```

## 장점

- SSG의 성능 + 데이터 최신성의 균형
- 전체 재빌드 불필요
- CDN 캐시 활용 가능

## 단점

- 재생성 전까지 stale 데이터 표시 가능
- 실시간 데이터에는 부적합
- Next.js 등 특정 프레임워크에 종속

## 적합한 사용 사례

- 주기적으로 업데이트되는 콘텐츠 (상품 카탈로그, 뉴스)
- 페이지 수가 많아 전체 빌드가 비현실적인 사이트
- 성능과 최신성 모두 필요한 경우

## 구현 예제 (Next.js App Router)

```tsx
// app/products/[id]/page.tsx

// revalidate = 60 → 60초마다 백그라운드에서 페이지 재생성
export const revalidate = 60

export async function generateStaticParams() {
  const products = await fetch('https://api.example.com/products').then(r => r.json())
  return products.map((p: { id: string }) => ({ id: p.id }))
}

// dynamicParams = true (기본값) → 빌드 시 없던 경로도 첫 요청 시 생성
export const dynamicParams = true

export default async function ProductPage({ params }: { params: { id: string } }) {
  const product = await fetch(`https://api.example.com/products/${params.id}`, {
    next: { revalidate: 60 }  // fetch 레벨에서도 ISR 설정 가능
  }).then(r => r.json())

  return (
    <main>
      <h1>{product.name}</h1>
      <p>가격: {product.price}원</p>
      <p>재고: {product.stock}개</p>
    </main>
  )
}
```

## Pages Router 방식 (레거시)

```tsx
// pages/products/[id].tsx
export async function getStaticPaths() {
  const products = await getAllProducts()
  return {
    paths: products.map(p => ({ params: { id: p.id } })),
    fallback: 'blocking'  // 없는 경로는 첫 요청 시 SSR 후 캐시
  }
}

export async function getStaticProps({ params }) {
  const product = await getProduct(params.id)
  return {
    props: { product },
    revalidate: 60  // 60초 후 재생성
  }
}
```
