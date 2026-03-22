# 10. Islands Architecture

아일랜드 아키텍처

## 동작 원리

- 페이지의 대부분을 **정적 HTML**로 서버 렌더링
- 인터랙티브한 부분만 독립적인 **"섬(island)"**으로 분리
- 각 island만 개별적으로 hydration (나머지는 JS 불필요)
- Astro가 대표 프레임워크 (React 컴포넌트를 island로 사용 가능)

```
┌──────────────────────────────────┐
│  정적 HTML (JS 없음)              │
│  ┌──────────┐                    │
│  │ Island 1 │ ← client:load     │
│  │ (React)  │   즉시 hydration  │
│  └──────────┘                    │
│                                  │
│  정적 텍스트, 이미지 등...         │
│                                  │
│  ┌──────────┐                    │
│  │ Island 2 │ ← client:visible  │
│  │ (React)  │   보일 때 hydration│
│  └──────────┘                    │
│                                  │
│  정적 푸터 (JS 없음)              │
└──────────────────────────────────┘
```

## Astro의 client 지시어

| 지시어 | hydration 시점 | 용도 |
|--------|---------------|------|
| `client:load` | 페이지 로드 즉시 | Above-the-fold 인터랙티브 요소 |
| `client:idle` | 브라우저 유휴 시간 | 비핵심 인터랙티브 요소 |
| `client:visible` | 뷰포트에 보일 때 | Below-the-fold 컴포넌트 |
| `client:media` | 미디어 쿼리 충족 시 | 반응형 전용 컴포넌트 |
| `client:only` | 클라이언트만 (SSR 스킵) | 브라우저 API 의존 컴포넌트 |
| *(없음)* | hydration 안 함 | 순수 서버 렌더링, JS 전송 없음 |

## 장점

- JS 전송량 극소화 (인터랙티브 부분만)
- 각 island가 독립적이라 장애 격리
- 뛰어난 성능 (정적 HTML 위주)
- Lighthouse 95~100 달성이 일반적

## 단점

- island 간 상태 공유가 어려움
- 복잡한 인터랙션이 많은 앱에는 부적합
- React 단독이 아닌 Astro 등 별도 프레임워크 필요

## 적합한 사용 사례

- 콘텐츠 중심 사이트에 일부 인터랙티브 위젯
- 블로그, 문서 사이트
- 마케팅 랜딩 페이지

## 구현 예제 (Astro + React)

### Step 1: Astro 프로젝트에 React 통합 추가

```bash
npm create astro@latest my-site
npx astro add react
```

### Step 2: React 컴포넌트 작성 (일반 React)

```tsx
// src/components/Counter.tsx — 일반 React 컴포넌트
import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  return (
    <button onClick={() => setCount(c => c + 1)}>
      클릭: {count}
    </button>
  )
}
```

```tsx
// src/components/Newsletter.tsx
import { useState } from 'react'

export default function Newsletter() {
  const [email, setEmail] = useState('')

  return (
    <form onSubmit={async (e) => {
      e.preventDefault()
      await fetch('/api/subscribe', {
        method: 'POST',
        body: JSON.stringify({ email })
      })
    }}>
      <input
        type="email"
        value={email}
        onChange={e => setEmail(e.target.value)}
        placeholder="이메일 구독"
      />
      <button type="submit">구독</button>
    </form>
  )
}
```

### Step 3: Astro 페이지에서 Island로 사용

```astro
---
// src/pages/index.astro
import Counter from '../components/Counter.tsx'
import Newsletter from '../components/Newsletter.tsx'
import ImageGallery from '../components/ImageGallery.tsx'
import MobileMenu from '../components/MobileMenu.tsx'
import Footer from '../components/Footer.astro'
---

<html>
<body>
  <h1>정적 콘텐츠 (JS 없음)</h1>
  <p>이 텍스트는 순수 HTML로 전송됩니다.</p>

  <!-- Island 1: 페이지 로드 즉시 hydration -->
  <Counter client:load />

  <!-- Island 2: 뷰포트에 보일 때만 hydration (성능 최적화) -->
  <ImageGallery client:visible />

  <!-- Island 3: 브라우저 유휴 시간에 hydration -->
  <Newsletter client:idle />

  <!-- Island 4: 모바일에서만 hydration -->
  <MobileMenu client:media="(max-width: 768px)" />

  <!-- client 지시어 없음 = 서버 렌더링만, JS 전송 없음 -->
  <Footer />
</body>
</html>
```
