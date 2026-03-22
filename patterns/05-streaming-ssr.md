# 5. Streaming SSR

스트리밍 서버 사이드 렌더링

## 동작 원리

- 전통적 SSR은 모든 데이터를 기다린 뒤 한 번에 HTML 전송
- Streaming SSR은 준비된 부분부터 **청크 단위로 점진적 전송**
- React 18의 `renderToPipeableStream` API 사용
- `<Suspense>` 경계로 스트리밍 단위를 정의

```
[전통 SSR]
서버: 데이터A 대기... 데이터B 대기... 데이터C 대기... → HTML 전체 전송
                                                          └─ TTFB 느림

[Streaming SSR]
서버: 셸 즉시 전송 ──→ 브라우저 (레이아웃 표시)
      데이터A 완료 ──→ 브라우저 (섹션A 표시)
      데이터B 완료 ──→ 브라우저 (섹션B 표시)
      데이터C 완료 ──→ 브라우저 (섹션C 표시)
      └─ TTFB 빠름, 점진적 콘텐츠 표시
```

## 장점

- TTFB 대폭 감소 (일부 콘텐츠를 즉시 전송)
- 느린 데이터 소스가 전체 페이지를 블로킹하지 않음
- 사용자가 점진적으로 콘텐츠를 볼 수 있음

## 단점

- 구현 복잡도 증가
- 스트리밍 순서와 로딩 UI 설계 필요
- 서버 인프라가 스트리밍을 지원해야 함

## 적합한 사용 사례

- 여러 독립적 데이터 소스에서 데이터를 가져오는 페이지
- 대시보드처럼 섹션별로 데이터 로딩 시간이 다른 경우
- 초기 콘텐츠를 빠르게 보여줘야 하는 경우

## 구현 예제 (Next.js App Router)

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react'

// 느린 데이터 소스 — 별도 Suspense 경계로 분리
async function RevenueChart() {
  const data = await fetch('https://api.example.com/revenue') // 2초 소요
  const revenue = await data.json()
  return <Chart data={revenue} />
}

async function RecentOrders() {
  const data = await fetch('https://api.example.com/orders')  // 3초 소요
  const orders = await data.json()
  return <OrderTable orders={orders} />
}

// 빠른 부분은 즉시 전송, 느린 부분은 준비되는 대로 스트리밍
export default function Dashboard() {
  return (
    <main>
      <h1>대시보드</h1>  {/* ← 즉시 전송 */}

      <Suspense fallback={<ChartSkeleton />}>
        <RevenueChart />  {/* ← 2초 후 스트리밍 */}
      </Suspense>

      <Suspense fallback={<TableSkeleton />}>
        <RecentOrders />  {/* ← 3초 후 스트리밍 */}
      </Suspense>
    </main>
  )
}
```

## loading.tsx를 이용한 자동 스트리밍

```tsx
// app/dashboard/loading.tsx
// Next.js가 자동으로 Suspense 경계를 생성
export default function Loading() {
  return <DashboardSkeleton />
}
```

## React 18 저수준 API (프레임워크 없이)

```tsx
// server.js — Express + React 18 Streaming
import express from 'express'
import { renderToPipeableStream } from 'react-dom/server'
import App from './App'

const app = express()

app.get('/', (req, res) => {
  const { pipe } = renderToPipeableStream(<App />, {
    bootstrapScripts: ['/client.js'],
    onShellReady() {
      res.setHeader('Content-Type', 'text/html')
      pipe(res)  // 셸 준비 즉시 스트리밍 시작
    },
    onError(error) {
      console.error(error)
      res.statusCode = 500
    }
  })
})
```
