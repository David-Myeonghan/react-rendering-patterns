# 6. RSC (React Server Components)

리액트 서버 컴포넌트

## 동작 원리

- 컴포넌트가 **서버에서만 실행**되고, JS 번들에 포함되지 않음
- HTML이 아닌 **React Flight 프로토콜**로 직렬화된 컴포넌트 트리를 스트리밍 전송
- 클라이언트 React 런타임이 이를 수신하여 DOM에 점진적으로 반영
- React 19부터 모든 컴포넌트는 **기본이 Server Component**
- 인터랙티브 컴포넌트만 `"use client"` 지시어로 Client Component로 지정

```
[서버]
Server Component (DB 접근, 무거운 라이브러리)
    │
    ├─ React Flight 프로토콜로 직렬화
    └─ 스트리밍 전송

[클라이언트]
    ├─ 직렬화된 트리를 DOM에 반영
    └─ Client Component만 hydration (JS 번들에 포함)
```

## 핵심 규칙

- Server Component → Client Component 렌더링 **가능**
- Client Component → Server Component import **불가**
- `"use client"`는 가능한 한 **말단(leaf) 컴포넌트**에만 적용

## 장점

- 클라이언트 JS 번들 크기 대폭 감소
- 서버에서 직접 DB/API 접근 가능
- 자동 코드 스플리팅

## 단점

- 학습 곡선이 가파름 (서버/클라이언트 경계 이해 필요)
- 인터랙션 중심 앱에서는 이점 제한적
- 프레임워크 지원 필요 (Next.js App Router 등)

## 적합한 사용 사례

- 콘텐츠 중심 사이트 (블로그, 문서, 마케팅 페이지)
- SEO 최적화가 필요한 앱
- 번들 사이즈를 최소화해야 하는 경우

## 구현 예제 (Next.js App Router)

### Server Component (기본값)

```tsx
// app/blog/[slug]/page.tsx — Server Component
// "use client" 없음 = Server Component
// 이 코드는 서버에서만 실행, JS 번들에 포함되지 않음

import { db } from '@/lib/db'           // 서버에서 직접 DB 접근!
import { formatDate } from '@/lib/utils'
import LikeButton from './LikeButton'   // Client Component import

export default async function BlogPost({ params }: { params: { slug: string } }) {
  // 서버에서 직접 DB 쿼리 (API 라우트 불필요)
  const post = await db.post.findUnique({ where: { slug: params.slug } })

  return (
    <article>
      <h1>{post.title}</h1>
      <time>{formatDate(post.createdAt)}</time>  {/* formatDate도 서버에서 실행 */}
      <div>{post.content}</div>

      {/* 인터랙티브 부분만 Client Component */}
      <LikeButton postId={post.id} initialCount={post.likes} />
    </article>
  )
}
```

### Client Component

```tsx
// app/blog/[slug]/LikeButton.tsx — Client Component
'use client'  // ← 이 파일만 클라이언트 JS 번들에 포함

import { useState } from 'react'

export default function LikeButton({ postId, initialCount }: {
  postId: string
  initialCount: number
}) {
  const [count, setCount] = useState(initialCount)

  return (
    <button onClick={() => {
      setCount(c => c + 1)
      fetch(`/api/posts/${postId}/like`, { method: 'POST' })
    }}>
      ♥ {count}
    </button>
  )
}
```

### 컴포넌트 구성 패턴

```
Server Component (Layout)          ← JS 번들 미포함
├── Server Component (Header)      ← JS 번들 미포함
├── Server Component (Content)     ← JS 번들 미포함
│   ├── Server Component (Article) ← JS 번들 미포함, DB 직접 접근
│   └── Client Component (Like)    ← JS 번들 포함, useState/onClick
└── Server Component (Footer)      ← JS 번들 미포함
```
