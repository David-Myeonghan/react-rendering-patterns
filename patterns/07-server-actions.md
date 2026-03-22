# 7. Server Actions

서버 액션

## 동작 원리

- `"use server"` 지시어로 서버에서 실행되는 함수를 정의
- 클라이언트에서 이 함수를 호출하면 자동으로 서버 RPC로 변환
- 폼 제출, 데이터 뮤테이션 등을 별도 API 엔드포인트 없이 처리
- **Progressive Enhancement**: JS가 로드되지 않아도 폼이 동작

```
[브라우저] form action={serverFn}
    │
    ├─ JS 로드됨: fetch로 서버 함수 호출 (SPA 경험)
    └─ JS 미로드: 기본 form POST로 동작 (Progressive Enhancement)
         │
         └─→ [서버] serverFn 실행 → DB 업데이트 → revalidate → 응답
```

## 장점

- API 라우트 보일러플레이트 제거
- 타입 안전한 서버-클라이언트 통신
- JS 없이도 폼 동작 (접근성 향상)

## 단점

- 복잡한 비동기 로직에는 제한적
- 디버깅 경계가 모호해질 수 있음

## 적합한 사용 사례

- 폼 제출 및 데이터 뮤테이션
- 장바구니 업데이트, 좋아요/댓글 등 간단한 서버 인터랙션

## 구현 예제

### 방법 1: 별도 파일에 Server Action 정의

```tsx
// app/actions/user.ts
'use server'  // ← 파일 전체가 서버에서 실행

import { db } from '@/lib/db'
import { revalidatePath } from 'next/cache'

export async function createUser(formData: FormData) {
  const name = formData.get('name') as string
  const email = formData.get('email') as string

  await db.user.create({ data: { name, email } })
  revalidatePath('/users')  // 캐시 무효화 → 목록 갱신
}
```

```tsx
// app/users/new/page.tsx — Server Component에서 form action 사용
import { createUser } from '@/app/actions/user'

export default function NewUserPage() {
  return (
    <form action={createUser}>  {/* JS 없이도 폼 제출 동작! */}
      <input name="name" placeholder="이름" required />
      <input name="email" type="email" placeholder="이메일" required />
      <button type="submit">가입</button>
    </form>
  )
}
```

### 방법 2: Client Component에서 Server Action 호출

```tsx
'use client'
import { createUser } from '@/app/actions/user'
import { useActionState } from 'react'

export default function SignupForm() {
  const [state, formAction, isPending] = useActionState(createUser, null)

  return (
    <form action={formAction}>
      <input name="name" required />
      <input name="email" type="email" required />
      <button disabled={isPending}>
        {isPending ? '처리 중...' : '가입'}
      </button>
      {state?.error && <p>{state.error}</p>}
    </form>
  )
}
```

### 방법 3: Server Component 내 인라인 Server Action

```tsx
// app/posts/[id]/page.tsx — Server Component
export default async function PostPage({ params }: { params: { id: string } }) {
  const post = await db.post.findUnique({ where: { id: params.id } })

  async function updateTitle(formData: FormData) {
    'use server'  // ← 인라인 서버 액션
    const title = formData.get('title') as string
    await db.post.update({ where: { id: params.id }, data: { title } })
    revalidatePath(`/posts/${params.id}`)
  }

  return (
    <form action={updateTitle}>
      <input name="title" defaultValue={post.title} />
      <button type="submit">수정</button>
    </form>
  )
}
```
