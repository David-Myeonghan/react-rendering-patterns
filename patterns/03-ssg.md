# 3. SSG (Static Site Generation)

정적 사이트 생성

## 동작 원리

- 빌드 타임에 모든 페이지를 미리 HTML로 생성
- 생성된 정적 파일을 CDN에서 직접 서빙
- Next.js의 `generateStaticParams`, Gatsby의 기본 동작

```
[빌드 타임]
    │
    ├─ 모든 경로 수집 (generateStaticParams)
    ├─ 각 경로별 데이터 fetch
    ├─ React → HTML 생성
    └─ 정적 HTML 파일들 출력
         │
         └─ CDN에 배포

[요청 시]
[브라우저] ── 요청 ──→ [CDN] ── 캐시된 HTML ──→ [브라우저]
                                                   (즉시 표시)
```

## 장점

- 가장 빠른 응답 속도 (CDN 캐시에서 즉시 제공)
- 서버 부하 없음
- 뛰어난 SEO

## 단점

- 빌드 시간이 페이지 수에 비례하여 증가
- 데이터 변경 시 전체 재빌드 필요
- 동적 콘텐츠 처리 불가

## 적합한 사용 사례

- 블로그, 문서 사이트
- 마케팅/랜딩 페이지
- 포트폴리오, 회사 소개 사이트

## 구현 예제 (Next.js App Router)

```tsx
// app/blog/[slug]/page.tsx

// 빌드 타임에 생성할 경로 목록 정의
export async function generateStaticParams() {
  const posts = await fetch('https://api.example.com/posts').then(r => r.json())
  return posts.map((post: { slug: string }) => ({ slug: post.slug }))
}

// 기본적으로 App Router는 이 페이지를 빌드 타임에 정적 생성
export default async function BlogPost({ params }: { params: { slug: string } }) {
  const post = await fetch(`https://api.example.com/posts/${params.slug}`, {
    cache: 'force-cache'  // 빌드 타임에 캐시 = SSG
  }).then(r => r.json())

  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  )
}
```

## Pages Router 방식 (레거시)

```tsx
// pages/blog/[slug].tsx
export async function getStaticPaths() {
  const posts = await getAllPosts()
  return {
    paths: posts.map(p => ({ params: { slug: p.slug } })),
    fallback: false
  }
}

export async function getStaticProps({ params }) {
  const post = await getPost(params.slug)
  return { props: { post } }
}

export default function BlogPost({ post }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  )
}
```
