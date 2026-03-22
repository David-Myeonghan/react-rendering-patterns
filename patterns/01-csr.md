# 1. CSR (Client-Side Rendering)

클라이언트 사이드 렌더링

## 동작 원리

- 서버가 최소한의 HTML 셸(`<div id="root">`)과 JS 번들을 전송
- 브라우저가 JS를 다운로드, 파싱, 실행하여 DOM을 동적으로 생성
- React의 전통적 기본 렌더링 방식 (Create React App, Vite 등)

```
[서버] ─── 빈 HTML + JS 번들 ──→ [브라우저]
                                    │
                                    ├─ JS 다운로드
                                    ├─ JS 파싱/실행
                                    ├─ API 호출 (fetch)
                                    └─ DOM 렌더링 완료
```

## 장점

- 초기 설정이 단순하고 서버 인프라 불필요 (CDN 호스팅 가능)
- 페이지 전환이 빠름 (SPA 특성)
- 풍부한 인터랙션 구현에 적합

## 단점

- 초기 로딩 느림 (빈 HTML → JS 다운로드 → 렌더링)
- SEO 불리 (크롤러가 빈 HTML을 봄)
- FCP/LCP 지표 열악

## 적합한 사용 사례

- 대시보드, 관리자 패널
- 로그인 뒤 비공개 콘텐츠
- 실시간 인터랙션 중심 앱 (채팅, 에디터)

## 구현 예제 (Vite + React)

### 프로젝트 생성

```bash
npm create vite@latest my-app -- --template react-ts
```

### 메인 컴포넌트

```tsx
// src/App.tsx — 모든 렌더링이 브라우저에서 발생
import { useState, useEffect } from 'react'

export default function App() {
  const [data, setData] = useState(null)

  useEffect(() => {
    // 브라우저에서 데이터 fetch
    fetch('/api/products')
      .then(res => res.json())
      .then(setData)
  }, [])

  if (!data) return <div>Loading...</div>
  return <ProductList products={data} />
}
```

### HTML 엔트리

```html
<!-- index.html — 빈 HTML 셸 -->
<!DOCTYPE html>
<html>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.tsx"></script>
</body>
</html>
```

### 엔트리 포인트

```tsx
// src/main.tsx
import { createRoot } from 'react-dom/client'
import App from './App'

createRoot(document.getElementById('root')!).render(<App />)
```
