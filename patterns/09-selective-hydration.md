# 9. Selective Hydration

선택적 하이드레이션

## 동작 원리

- React 18에서 도입된 기능
- `<Suspense>`와 `React.lazy()`를 결합하여 컴포넌트별로 **독립적으로 hydration**
- 사용자가 상호작용하는 영역을 **우선적으로 hydration** (우선순위 기반)
- 나머지 영역은 유휴 시간에 점진적으로 hydration

```
[전통적 Hydration]
HTML 수신 → 전체 JS 다운로드 → 전체 hydration → 인터랙션 가능
                                                    └─ TTI 느림

[Selective Hydration]
HTML 수신 → 셸 JS 다운로드 → 셸 hydration → 일부 인터랙션 가능
                │
                ├─ 사용자가 클릭한 영역 → 우선 hydration
                ├─ 위 영역 → 다음 우선순위
                └─ 나머지 → 유휴 시간에 hydration
```

## 장점

- 전체 페이지 hydration을 기다리지 않고 일부 인터랙션 가능
- 사용자 행동에 반응하는 지능적 hydration 순서
- TTI 개선
- JS 페이로드 20% 감소, INP 약 40% 개선 (Wix 사례)

## 단점

- Suspense 경계 설계 복잡도 증가
- hydration 전 컴포넌트와의 인터랙션은 지연될 수 있음

## 구현 예제 (React 18+)

```tsx
// 비핵심 컴포넌트를 React.lazy로 코드 스플리팅
// → Suspense 경계마다 독립적으로 hydration
import { Suspense, lazy } from 'react'

const Comments = lazy(() => import('./Comments'))      // 지연 로딩
const Sidebar = lazy(() => import('./Sidebar'))
const RelatedPosts = lazy(() => import('./RelatedPosts'))

export default function BlogPost({ post }) {
  return (
    <main>
      {/* 이 영역은 즉시 hydration */}
      <article>
        <h1>{post.title}</h1>
        <div>{post.content}</div>
      </article>

      {/* 사용자가 클릭하면 이 영역을 우선 hydration */}
      <Suspense fallback={<CommentsSkeleton />}>
        <Comments postId={post.id} />
      </Suspense>

      {/* 유휴 시간에 hydration */}
      <Suspense fallback={<SidebarSkeleton />}>
        <Sidebar />
      </Suspense>

      {/* 스크롤하여 보일 때 hydration */}
      <Suspense fallback={<RelatedSkeleton />}>
        <RelatedPosts category={post.category} />
      </Suspense>
    </main>
  )
}
```

### 클라이언트 엔트리

```tsx
// client entry — hydrateRoot 사용 (React 18+)
import { hydrateRoot } from 'react-dom/client'
import App from './App'

hydrateRoot(document.getElementById('root')!, <App />)
// React가 Suspense 경계를 기준으로 자동 선택적 hydration 수행
```

### React 19에서의 개선

```tsx
// React 19 — 더 세밀한 Suspense 경계
export default function ProductPage({ product }) {
  return (
    <main>
      <h1>{product.name}</h1>

      {/* 중요한 인터랙션 — 즉시 hydration */}
      <Suspense fallback={<p>Loading...</p>}>
        <AddToCartButton product={product} />
      </Suspense>

      {/* 비핵심 콘텐츠 — 지연 hydration */}
      <Suspense fallback={<p>Loading reviews...</p>}>
        <LazyReviews productId={product.id} />
      </Suspense>
    </main>
  )
}
```
