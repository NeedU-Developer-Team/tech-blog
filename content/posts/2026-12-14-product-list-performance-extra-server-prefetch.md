---
title: 카드 이미지가 5초 가까이 지나서야 요청되고 있었어요
description: 상품 목록 첫 진입 시 하이드레이션, 로그인 확인, 목록 API가 요청 워터폴을 이뤄 LCP 이미지 요청이 늦어지고 있었습니다. 첫 페이지를 서버에서 prefetch해 TanStack Query 캐시로 하이드레이션하여, 이미지 첫 요청을 4,930ms에서 669ms로, LCP를 6,012ms에서 2,116ms로 줄인 과정을 정리했습니다.
date: 2026-12-14
author: 김주희
category: Frontend
tags: [Next.js, TanStack Query, 서버 컴포넌트, 하이드레이션, 성능 최적화]
featured: false
---

안녕하세요, NeedU 프론트엔드 개발자 김주희입니다.

이 글에서는 **상품 목록에 처음 들어오는 순간**을 다룹니다. 첫 페이지 데이터를 서버에서 미리 받아, 한참 뒤에야 시작되던 카드 이미지 요청을 앞당긴 과정을 정리했습니다.

## 카드 이미지가 5초 가까이 지나서야 요청됐습니다

[조건을 바꿔도 목록이 사라지지 않게](https://needu-developer-team.github.io/tech-blog/posts/product-list-performance-1-keep-previous-list/) 고친 뒤, 첫 진입도 함께 재 봤습니다. LCP 요소인 첫 번째 카드 이미지가 늦게 떴습니다. 개발자 도구의 Network 탭을 열어 보니, 카드 이미지 요청 자체가 한참 뒤에야 시작되고 있었습니다.

로컬 프로덕션 빌드에 목업 데이터를 넣고, 앞에 Caddy를 리버스 프록시로 두어 HTTPS로 접속했습니다. 뷰포트는 390×844, CPU는 `4x slowdown`, 네트워크는 `Slow 4G`로 스로틀링했고, `Disable cache`를 켠 상태에서 5번씩 재서 중앙값으로 비교했습니다.

| 지표 | 개선 전 |
| --- | --- |
| 카드 이미지 첫 요청 | 4,930ms |
| LCP (첫 번째 카드) | 6,012ms |
| Above the fold 카드 9장 이미지 수신 완료 | 6,221ms |
| TTFB | 30ms |

### 카드 이미지 첫 요청이란

상품 카드의 사진은 HTML에 들어 있는 것이 아니라, 이미지 서버에 있는 별도 파일입니다. 브라우저가 사진을 그리려면 다음 순서를 거칩니다.

1. **이미지 URL 확보:** 사진 URL은 목록 API 응답의 `productImageUrl`에 들어 있습니다.
2. **이미지 요청:** 브라우저가 그 URL로 GET 요청을 보냅니다.
3. **다운로드:** 이미지 서버가 파일을 보내고, 브라우저가 받습니다.
4. **렌더링:** 받은 사진을 카드 위치에 그립니다.

**카드 이미지 첫 요청**은 내비게이션 시작부터, 브라우저가 첫 번째 카드 사진의 요청(2번)을 보낸 시점까지의 시간입니다. Network 탭에서 해당 이미지 요청이 시작된 시점으로 쟀습니다.

이 화면의 LCP 요소가 첫 번째 카드 사진이라서, 이 값은 LCP가 빨라질 수 있는 하한선이 됩니다. 요청을 보내기 전에는 사진을 그릴 수 없기 때문입니다. LCP를 구간으로 나누면 아래와 같습니다.

| 구간 | 의미 |
| --- | --- |
| TTFB | HTML의 첫 바이트가 도착할 때까지 |
| Resource load delay | HTML 도착 후 LCP 이미지 요청을 보내기까지 |
| Resource load duration | LCP 이미지를 다운로드하는 시간 |
| Element render delay | 받은 이미지를 화면에 그리기까지 |

개선 전에는 TTFB가 30ms인데 이미지 요청이 4,930ms에 나갔으니, LCP 6,012ms 중 약 4.9초가 **resource load delay**였습니다. 이번 작업의 목표는 이 구간을 줄이는 것이었습니다.

TTFB는 30ms로 아주 빨랐습니다. HTML은 바로 도착하는데, 이미지 요청은 5초 가까이 지나서야 나가고 있었습니다. 그 사이에 무슨 일이 있었는지 살펴봤습니다.

## 요청 워터폴이 세 단계로 이어져 있었습니다

요청 흐름을 따라가 보니, LCP 이미지의 리소스 발견(resource discovery)까지 브라우저가 세 단계를 **직렬로** 기다리는 요청 워터폴(request waterfall)이 있었습니다.

![상품 목록 첫 진입 시 LCP 이미지 요청까지의 요청 워터폴 비교. 개선 전에는 목록이 없는 SSR HTML 도착, JS 다운로드와 하이드레이션, 클라이언트 세션 확인, 목록 API 요청이 직렬로 이어져 4,930ms에 LCP 이미지를 요청했고 LCP는 6,012ms였다. 개선 후에는 서버 컴포넌트가 proxy 세션 헤더를 읽고 fetchInfiniteQuery로 첫 페이지를 prefetch한 뒤 카드 20장이 SSR된 HTML을 보내, 669ms에 LCP 이미지를 요청하고 LCP가 2,116ms가 되었다](/images/2026-12-14-product-list-performance-extra-server-prefetch/request-waterfall.svg "LCP 이미지 요청까지의 요청 워터폴 (위: 개선 전, 아래: 개선 후)")

1. **JS 다운로드와 하이드레이션까지:** SSR된 HTML에는 목록이 없었습니다. 클라이언트 컴포넌트가 하이드레이션되고 `useEffect`가 실행되어야 요청을 시작할 수 있었습니다.
2. **로그인 확인(`/auth/session`) 응답까지:** 목록 화면은 사용자 닉네임을 탭에 보여 주기 때문에, 먼저 클라이언트에서 세션을 확인했습니다. 응답 전까지는 "사용자 정보를 불러오는 중이에요"라는 로딩 문구만 렌더링됐습니다.
3. **목록 API 응답까지:** 세션 확인이 끝나야 목록 컴포넌트가 마운트되고, 그제야 첫 페이지 20개를 요청했습니다.

```tsx
// 개선 전: 브라우저에서 로그인 사용자를 확인한 뒤에야 목록을 그림
useEffect(() => {
  checkLoginValidity().then(({ user }) => setLoginUser(user));
}, []);

if (!loginUser) {
  return <p role="status">사용자 정보를 불러오는 중이에요.</p>;
}
```

이미지 URL은 목록 API 응답 안에 있습니다. 그래서 앞의 세 단계가 모두 끝나야 브라우저가 이미지를 요청할 수 있었습니다. Lighthouse도 같은 지점을 짚었습니다. LCP request discovery 진단에서 **LCP 이미지를 초기 문서에서 발견할 수 없다**고 표시했습니다.

### 병목은 이미지가 아니라 목록 데이터였습니다

LCP가 이미지라면 보통 먼저 떠올리는 방법은 **이미지를 더 빨리 받는 것**입니다. `<link rel="preload">`로 미리 받거나, `fetchpriority="high"`로 우선순위를 올리거나, 이미지 용량을 줄이는 방법입니다.

그런데 앞에서 나눈 LCP 구간에 측정값을 대입해 보면 이야기가 달라집니다.

| 구간 | 개선 전 | 비중 |
| --- | --- | --- |
| TTFB + Resource load delay (이미지 요청 전까지) | 약 4,930ms | 약 82% |
| Resource load duration + Element render delay (이미지 요청 후 LCP까지) | 약 1,080ms | 약 18% |

LCP 6,012ms 가운데 약 4.9초가 **이미지를 요청하기도 전에** 지나가고 있었습니다. 이미지를 받는 속도를 높이는 방법은 뒤쪽 약 1.1초 구간만 줄일 수 있습니다.

이미지 쪽 최적화로는 앞쪽 구간을 줄일 수 없는 이유도 있었습니다.

| 접근 | 줄이는 구간 | 이 화면에서의 한계 |
| --- | --- | --- |
| 이미지 `preload` | Resource load delay | 이미지 URL이 사용자별 추천 데이터 안에 있어, HTML을 만드는 시점에는 URL을 알 수 없음 |
| `fetchpriority="high"` | Resource load duration | 요청이 시작된 뒤의 우선순위만 바꿈. 요청 시작 자체는 그대로 4.9초 |
| 이미지 압축·리사이즈 | Resource load duration | 약 1.1초 구간에만 해당 |

게다가 이미지를 먼저 받아 두더라도, 카드는 목록 데이터가 도착해야 렌더링됩니다. LCP는 이미지가 **화면에 그려진** 시점이므로, 결국 목록 데이터를 기다리는 시간에 묶여 있습니다.

정리하면 병목은 **이미지를 얼마나 빨리 받느냐가 아니라, 목록 데이터를 언제 받느냐**였습니다. 이미지 URL도, 카드 렌더링도 모두 목록 데이터에 달려 있었기 때문입니다. 그래서 질문을 "이미지를 어떻게 빨리 받을까"에서 **"목록 데이터를 어떻게 HTML보다 먼저 받을까"**로 바꿨습니다.

## 메인페이지처럼 서버 컴포넌트로 바꾸면 끝일까

메인페이지에서 [데이터 요청을 서버로 옮기며](https://needu-developer-team.github.io/tech-blog/posts/main-page-performance-2-server-rendering/) 비슷한 문제를 푼 적이 있습니다. 그때는 페이지를 서버 컴포넌트로 바꿔, HTML을 만들 때 서버에서 데이터를 조회하도록 했습니다.

그런데 상품 목록은 메인페이지와 사정이 달랐습니다. 메인페이지의 추천 상품은 한 번 받아서 보여 주면 끝이지만, 상품 목록은 그 뒤에도 할 일이 많습니다.

- 카테고리와 예산을 바꾸면 **조건별로 다시 조회**합니다.
- 아래로 내리면 **다음 페이지를 이어서** 불러옵니다.
- 이미 본 조건으로 돌아가면 바로 보여 주려고, 조건별 결과를 **TanStack Query 캐시**에 두고 다시 씁니다.

모두 클라이언트 상태에 의존하는 동작이라, 목록을 통째로 서버 컴포넌트로 옮길 수는 없었습니다. 필요한 것은 **첫 페이지만 서버에서 prefetch해 클라이언트 쿼리 캐시로 하이드레이션하는** 방법이었습니다. 세 가지를 비교했습니다.

| 방법 | 장점 | 단점 |
| --- | --- | --- |
| 목록 전체를 서버 컴포넌트로 전환 | 클라이언트 요청이 사라짐 | 조건 변경, 무한 스크롤, 캐시를 모두 다시 설계해야 함 |
| 서버에서 받은 첫 페이지를 props로 넘겨 `initialData`로 사용 | 구조가 단순함 | 목록 컴포넌트까지 prop drilling이 필요하고, 컴포넌트가 처음 구독하는 쿼리에 데이터가 묶임 |
| 서버에서 `prefetch`해 `dehydrate`하고 `HydrationBoundary`로 전달 | 쿼리 키 단위로 캐시에 들어가, 목록 코드는 그대로 둘 수 있음 | 서버와 클라이언트가 쿼리 키와 페이지 설정을 똑같이 맞춰야 함 |

세 번째 방법을 골랐습니다. 목록 컴포넌트는 기존 `useInfiniteQuery`를 그대로 쓰고, 서버는 같은 쿼리 키로 캐시를 미리 채워 두기만 하면 됩니다. 쿼리 키가 다르면 캐시 미스가 나서 평소처럼 클라이언트에서 요청할 뿐이라, 다른 조건의 데이터가 잘못 보일 걱정도 없었습니다.

## 로그인 확인부터 서버로 옮겼습니다

먼저 클라이언트의 세션 확인 대기부터 없앴습니다. 메인페이지 때와 마찬가지로, Next.js proxy(미들웨어)가 이미 세션을 검증하고 있었습니다. proxy가 요청 헤더에 담아 둔 사용자 정보를 서버 컴포넌트에서 `headers()`로 읽어, 목록 화면에 props로 넘겼습니다.

```tsx
// proxy가 검증한 세션 정보를 사용해 클라이언트의 로그인 확인 대기 생략
const loginUser = await getServerLoginUser();

if (!loginUser) {
  redirect("/login");
}
```

이제 클라이언트는 세션 확인 요청 없이 바로 목록을 렌더링합니다. "사용자 정보를 불러오는 중이에요" 로딩 문구도 함께 사라졌습니다.

## 서버와 클라이언트가 같은 쿼리 키를 쓰게 했습니다

다음은 첫 페이지를 서버에서 prefetch하는 일입니다. 흐름은 아래와 같습니다.

![서버 prefetch와 하이드레이션 흐름. 서버 컴포넌트는 요청 단위로 QueryClient를 생성하고 fetchInfiniteQuery로 조건 없는 첫 페이지를 prefetch한 뒤 dehydrate로 캐시 상태를 직렬화한다. 직렬화된 상태는 RSC payload로 전달되고, 클라이언트의 HydrationBoundary가 QueryCache에 hydrate한다. useInfiniteQuery가 동일한 쿼리 키를 구독해 캐시 히트가 나고, staleTime 5분으로 refetch를 생략한다. 다음 페이지는 fetchNextPage로 클라이언트에서 요청한다](/images/2026-12-14-product-list-performance-extra-server-prefetch/hydration-flow.svg "서버 prefetch 캐시를 클라이언트가 hydrate하는 흐름")

### 1. 쿼리 설정을 한곳에 모았습니다

서버에서 채운 캐시를 클라이언트가 쓰려면, 둘이 **똑같은 쿼리 키**로 조회해야 합니다. 무한 쿼리라서 `initialPageParam`과 `getNextPageParam`도 같아야 합니다. 하나라도 어긋나면 캐시 미스가 나서 클라이언트가 다시 요청합니다.

그래서 목록 훅 안에 있던 설정을 공용 파일로 꺼냈습니다.

```ts
// 서버 선조회와 클라이언트 무한 쿼리가 함께 쓰는 내 추천 상품 쿼리 설정
export const PERSONAL_RECOMMENDATIONS_PAGE_SIZE = 20;
export const PERSONAL_RECOMMENDATIONS_INITIAL_PAGE_PARAM = null as string | null;

export function getPersonalRecommendationsQueryKey({ category, minPrice, maxPrice }) {
  return ["personal-recommendations", { category, minPrice, maxPrice }] as const;
}

export function getPersonalRecommendationsNextPageParam(lastPage) {
  return lastPage.hasNext ? lastPage.nextCursor : null;
}
```

조건이 없을 때 쿼리 키는 `["personal-recommendations", {}]`가 됩니다. 클라이언트에서 조건 값이 모두 `undefined`여도, TanStack Query는 쿼리 키를 해싱할 때 `JSON.stringify`를 쓰므로 `undefined` 값이 빠지고 서버의 키와 같은 해시가 됩니다.

### 2. 서버에서 첫 페이지를 prefetch해 캐시에 담았습니다

상품 목록 페이지(서버 컴포넌트)에서 요청마다 `QueryClient`를 새로 만들고, `fetchInfiniteQuery`로 첫 페이지를 조회했습니다. 카테고리 목록 조회와는 의존성이 없어서 `Promise.all`로 병렬 실행했습니다.

```tsx
const queryClient = new QueryClient();
// 친구에게 보여지는 상품 탭은 다른 목록을 사용하므로 내 추천 탭으로 진입할 때만 선조회함
const [categories] = await Promise.all([
  getProductCategoriesOrRedirect(),
  tab === "shared" ? undefined : prefetchInitialPersonalRecommendations(queryClient),
]);

return (
  <HydrationBoundary state={dehydrate(queryClient)}>
    <PersonalRecommendationsContent loginUser={loginUser} categories={categories} />
  </HydrationBoundary>
);
```

`QueryClient`를 요청마다 새로 만드는 이유는, 서버에서 하나를 공유하면 요청 간에 캐시가 공유되어 **다른 사용자의 추천 목록이 노출될 수 있기 때문**입니다. `dehydrate`는 캐시 상태를 직렬화하고, 클라이언트의 `HydrationBoundary`가 이를 쿼리 캐시에 다시 채워 넣습니다. SSR된 HTML에도 첫 페이지 카드 20장이 그대로 들어갑니다.

### 3. 하이드레이션 직후 refetch를 막았습니다

한 가지 더 챙길 것이 있었습니다. 이대로라면 하이드레이션한 첫 페이지를 클라이언트가 **곧바로 refetch**하게 됩니다.

원인은 `staleTime`입니다. 프로젝트 기본값이 `0`이라, 하이드레이션한 데이터도 받은 순간부터 stale 상태가 됩니다. 그러면 목록 컴포넌트가 마운트되는 순간 같은 20개를 다시 요청합니다.

추천 목록은 사용자가 목록을 보는 동안 저절로 바뀌지 않습니다. 바뀌는 시점은 채팅에서 취향 분석을 확정할 때뿐이고, 그때마다 **새 추천 상품이 기존 목록에 추가**됩니다. 목록은 추천 점수순으로 정렬되고, 점수가 같으면 최근에 추천된 상품이 위에 옵니다. 그래서 내 추천 목록의 `staleTime`을 5분으로 늘리고, 대신 **취향 분석을 확정하는 순간 내 추천 쿼리를 모두 `removeQueries`로 제거하도록** 했습니다.

```ts
// 취향 분석 확정으로 추천 결과가 새로 만들어졌을 때 이전 조건의 목록이 보이지 않도록 모든 조건의 캐시를 지움
export function clearPersonalRecommendationsCache(queryClient: QueryClient) {
  queryClient.removeQueries({ queryKey: ["personal-recommendations"] });
}
```

채팅 화면에서 분석 확정 응답을 받으면 이 함수를 호출한 뒤 상품 목록으로 이동합니다. 5분이라는 값은 TanStack Query의 `gcTime` 기본값과 맞춘 것입니다.

기존 상품은 분석 후에도 그대로 유효한데 캐시를 통째로 지운 이유는, **캐시에 저장된 페이지가 새 목록과 어긋나기 때문**입니다.

- **새 상품이 캐시에 없습니다:** 새 추천은 점수 순서에 맞춰 목록에 추가되지만, 캐시의 첫 페이지는 추가 전에 받은 것입니다. `staleTime`이 5분이라 이 캐시는 fresh로 취급되어 refetch도 일어나지 않습니다. 그대로 두면 분석 결과를 보러 왔는데 새 상품이 보이지 않습니다.
- **모든 조건의 캐시가 같은 문제를 가집니다:** 서버는 필터 없는 첫 페이지만 다시 prefetch합니다. "리빙"이나 특정 예산 같은 다른 조건의 캐시는 추가 전 목록 그대로 남습니다. 첫 페이지 응답에 함께 오는 `priceRange`(예산 슬라이더의 범위)도 새 상품의 가격에 따라 달라질 수 있습니다. 그래서 키 하나가 아니라 `["personal-recommendations"]`로 시작하는 모든 쿼리를 지웠습니다.

`invalidateQueries`로 다시 받게 하는 방법도 있었지만 쓰지 않았습니다. 무한 쿼리를 invalidate하면 **캐시에 쌓인 페이지를 첫 페이지부터 전부 다시 요청**합니다. 스크롤로 10페이지를 봤다면 10번입니다. 그동안 새 상품이 없는 기존 목록이 먼저 보이고, 응답이 오면 점수 순서에 맞춰 새 상품이 끼어들면서 그 아래 카드가 밀려납니다.

`removeQueries`로 비우면 상품 목록으로 이동할 때 서버가 새 첫 페이지를 prefetch해 넘겨줍니다. 요청은 첫 페이지 한 번뿐이고, 처음부터 **새 상품까지 반영된 목록**으로 시작합니다.

## 필터 없는 내 추천 첫 페이지만 prefetch했습니다

prefetch 범위는 일부러 좁게 잡았습니다.

- **필터가 없는 첫 페이지만:** 서버가 알 수 있는 것은 URL(`searchParams`)뿐입니다. 처음 진입하는 사용자는 항상 필터 없는 목록을 보므로, 그 쿼리 하나만 prefetch하면 됐습니다.
- **내 추천 탭만:** "친구에게 보여지는 상품" 탭(`?tab=shared`)은 다른 API와 다른 쿼리 키를 씁니다. 이 탭으로 진입할 때는 prefetch를 건너뛰고, 범위 밖 작업으로 남겨 두었습니다.

오류 처리도 나눴습니다. 세션이 만료된 401 응답은 로그인 화면으로 리다이렉트하고, 그 밖의 오류는 **prefetch 결과 없이 렌더링합니다.** prefetch는 어디까지나 초기 렌더링을 앞당기기 위한 최적화라서, 실패해도 클라이언트에서 평소처럼 다시 요청하면 되기 때문입니다.

```tsx
async function prefetchInitialPersonalRecommendations(queryClient: QueryClient) {
  try {
    await queryClient.fetchInfiniteQuery({
      queryKey: getPersonalRecommendationsQueryKey({}),
      queryFn: getServerPersonalRecommendationsFirstPage,
      initialPageParam: PERSONAL_RECOMMENDATIONS_INITIAL_PAGE_PARAM,
      getNextPageParam: getPersonalRecommendationsNextPageParam,
    });
  } catch (error) {
    if (error instanceof ServerApiError && error.status === 401) {
      redirect("/login");
    }

    // 그 외 오류는 선조회 결과 없이 렌더링해 클라이언트에서 다시 조회하도록 둠
  }
}
```

## 이미지 요청이 4.9초에서 0.7초로

같은 조건으로 다시 재 봤습니다.

| 지표 (5회 중앙값) | 개선 전 | 개선 후 | 변화 |
| --- | --- | --- | --- |
| 카드 이미지 첫 요청 | 4,930ms | **669ms** | −86% |
| LCP (첫 번째 카드) | 6,012ms | **2,116ms** | −65% |
| Above the fold 카드 9장 이미지 수신 완료 | 6,221ms | **2,355ms** | −62% |
| FCP | 748ms | 748ms | 변화 없음 |
| TTFB | 30ms | 185ms | +154ms |
| CLS | 0 | 0 | 변화 없음 |

이제 LCP 이미지 URL이 초기 HTML에 포함되어, 브라우저가 JS를 기다리지 않고 문서를 파싱해 스타일을 계산하는 시점에 바로 이미지를 요청합니다. 당시 카드 이미지는 인라인 `background-image`로 그리고 있어 프리로드 스캐너의 대상은 아니었지만, 그래도 하이드레이션 이후보다 훨씬 이른 시점입니다. 하이드레이션, 세션 확인, 목록 API로 이어지던 요청 워터폴이 통째로 빠지면서 이미지 첫 요청이 약 4.3초 앞당겨졌고, LCP도 약 3.9초 줄었습니다.

Lighthouse(모바일, 3회 중앙값)로도 확인했습니다.

| 지표 | 개선 전 | 개선 후 |
| --- | --- | --- |
| 성능 점수 | 86 | **90** |
| LCP | 4.2s | **3.5s** |
| Speed Index | 2.0s | **0.9s** |
| LCP request discovery: 초기 문서에서 발견 가능 | ✗ | **✓** |

처음 문제로 짚었던 LCP request discovery 진단이 통과로 바뀌었습니다.

## 공짜는 아니었습니다

**TTFB가 늘었습니다.** 서버가 prefetch를 마친 뒤에 응답하므로 TTFB가 30ms에서 185ms로 늘었습니다. 측정은 150ms 지연을 넣은 목업으로 했기 때문에, 실제 서비스에서는 추천 API의 응답 시간만큼 더 늘어납니다. 그동안 빈 화면이 보이지 않도록, 이후 작업에서 Suspense fallback으로 목록 모양의 스켈레톤(`loading.tsx`)을 붙였습니다.

**채팅 화면과 상품 목록 캐시 사이에 결합이 생겼습니다.** `staleTime`을 5분으로 두는 대신, 취향 분석을 확정하는 채팅 화면이 상품 목록 캐시를 직접 무효화하게 됐습니다. 추천 결과를 바꾸는 흐름이 새로 생기면, 그곳에서도 캐시를 무효화해야 한다는 점을 기억해야 합니다.

**다른 기기에서 분석을 확정하면 최대 5분간 stale 데이터가 보일 수 있습니다.** 캐시를 무효화하는 것은 분석을 확정한 그 브라우저뿐이기 때문입니다. 추천이 자주 바뀌지 않는 서비스 특성상 받아들일 수 있는 범위라고 판단했습니다.

**비교할 수 없게 된 지표도 있었습니다.** 기존에 쓰던 계측 지표 `product-list:page-load`는, 개선 후에는 목록이 SSR되어 오기 때문에 **하이드레이션이 끝난 시점**을 뜻하게 됐습니다. 개선 전후의 정의가 달라서 이번 비교에서는 뺐습니다.

TBT는 70ms에서 100ms로 늘었지만 회차별로 60~130ms를 오가서, 이번 변경 때문인지는 판단하지 못했습니다. Lighthouse의 CLS 0.031~0.032는 웹폰트의 `font-display: swap`으로 생긴 레이아웃 시프트로, 이번 작업과는 관계가 없었습니다.

## 마무리

| 지표 | 개선 전 | 개선 후 |
| --- | --- | --- |
| 카드 이미지 첫 요청 | 4,930ms | **669ms** |
| LCP | 6,012ms | **2,116ms** |
| Lighthouse 성능 점수 | 86 | **90** |
| TTFB | 30ms | 185ms |

이번 작업으로 배운 것은 **병목이 어디에 있는지 구간을 나눠 보는 것**의 중요성이었습니다. LCP가 이미지라서 처음에는 이미지를 빨리 받는 방법부터 떠올렸지만, 실제 병목은 이미지가 아니라 목록 데이터를 받는 시점이었습니다. 목록 API도, 이미지도 그대로인데, 데이터를 HTML보다 먼저 받아 요청 워터폴을 걷어낸 것만으로 LCP가 4초 가까이 줄었습니다.

이제 이미지 URL이 초기 HTML에 들어 있으니, 그동안 쓸 수 없었던 `fetchpriority="high"` 같은 이미지 쪽 최적화도 의미가 생겼습니다.

이렇게 첫 화면을 SSR로 보내는 구조는 [가상 스크롤을 붙일 때](https://needu-developer-team.github.io/tech-blog/posts/product-list-performance-4-virtual-scroll/)도 지켜야 할 조건이 됐습니다. 읽어 주셔서 감사합니다!
