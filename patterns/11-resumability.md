# 11. Resumability

리줌어빌리티

## 동작 원리

- 기존 hydration의 근본적 대안
- 서버에서 렌더링한 상태를 **직렬화하여 HTML에 임베딩**
- 클라이언트에서 JS를 다시 실행하지 않고, 서버 상태를 그대로 **이어받음(resume)**
- 이벤트 발생 시 해당 핸들러의 JS만 **지연 로딩**
- Qwik 프레임워크가 대표적 (React 생태계는 아니지만 개념적으로 중요)

```
[전통적 Hydration]
서버 렌더링 → HTML 전송 → JS 다운로드 → 전체 재실행 (hydration) → 인터랙티브
                                          └─ 비용 큼

[Resumability]
서버 렌더링 → 상태 직렬화 → HTML에 임베딩 → 전송 → 즉시 인터랙티브
                                                      │
                                         이벤트 발생 시 해당 핸들러 JS만 로드
                                                      └─ 비용 ~0
```

## 장점

- Hydration 비용 제로 (JS 재실행 없음)
- 초기 JS 로드 극소화
- TTI ≈ FCP (즉시 인터랙티브)

## 단점

- React 생태계와 직접 호환되지 않음
- 생태계 미성숙
- 학습 곡선 높음

## Hydration vs Resumability 비교

| 항목 | Hydration | Resumability |
|------|-----------|-------------|
| 초기 JS 실행 | 전체 컴포넌트 트리 재실행 | 없음 |
| TTI | FCP보다 늦음 | FCP와 동일 |
| 이벤트 핸들러 | 모두 미리 등록 | 이벤트 발생 시 로드 |
| 프레임워크 | React, Vue, Svelte 등 | Qwik |
| 상태 복원 | JS로 재계산 | HTML에서 역직렬화 |

## 구현 예제 (Qwik — 참고용)

> Qwik은 React가 아니지만, Resumability 개념을 이해하기 위한 참고 예제입니다.

```tsx
// src/routes/index.tsx — Qwik의 Resumability
import { component$, useSignal } from '@builder.io/qwik'

// $로 끝나는 함수는 지연 로딩 경계
// 이벤트 발생 시에만 해당 핸들러의 JS를 다운로드
export default component$(() => {
  const count = useSignal(0)

  return (
    <main>
      <h1>Qwik Resumability</h1>
      <p>초기 JS 로드: 0KB</p>

      {/* 버튼 클릭 시에만 이 핸들러의 JS를 다운로드 */}
      <button onClick$={() => count.value++}>
        클릭: {count.value}
      </button>
    </main>
  )
})
// 서버 렌더링 결과가 직렬화되어 HTML에 포함
// 클라이언트에서 hydration 없이 바로 인터랙티브
```

### 생성되는 HTML (개념)

```html
<!-- Qwik이 생성하는 HTML -->
<main>
  <h1>Qwik Resumability</h1>
  <p>초기 JS 로드: 0KB</p>
  <button on:click="chunk-abc.js#handler_0">
    클릭: 0
  </button>
</main>

<!-- 상태가 직렬화되어 HTML에 포함 -->
<script type="qwik/json">
  {"ctx": {"count": 0}, "refs": {...}}
</script>

<!-- 클릭 시에만 chunk-abc.js를 다운로드하여 실행 -->
```

## React에서의 유사 패턴

React 자체는 Resumability를 지원하지 않지만, 유사한 효과를 얻을 수 있는 접근:

- **React Server Components**: 서버 전용 컴포넌트는 클라이언트에서 실행되지 않음
- **Selective Hydration**: 필요한 부분만 점진적으로 hydration
- **Islands Architecture (Astro)**: 인터랙티브 부분만 선택적 hydration
