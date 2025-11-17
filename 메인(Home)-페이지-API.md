### 1-1. Hero 섹션 — 평점 상위 최신 영화
```js
GET /discover/movie
  ?region=KR
  &sort_by=vote_average.desc
  &primary_release_date.gte={6개월 전}
  &vote_count.gte=100
  &page=1
```
| 항목 | 내용 |
| --- | --- |
| 사용 함수 | `fetchHeroMovies()` |
| 목적 | 최근 6개월 내 개봉 + 평점 상위 영화 중 상위 5개 |
| 주요 파라미터 | `region`, `sort_by`, `primary_release_date.gte`, `vote_count.gte`, `page` |
| 사용 필드 예시 | `id`, `title`, `overview`, `backdrop_path`, `poster_path`, `vote_average`, `release_date`, `genre_ids` |

### 1-2. Trending 섹션 – 인기 영화
```js
GET /trending/movie/{period}  // period = "day" | "week"
```

| 항목       | 내용                                                                                        |
| ---------- | ------------------------------------------------------------------------------------------- |
| 사용 함수    | `fetchTrendingMovies(period)`                                                               |
| 목적       | 하루/일주일 단위 TMDB 트렌딩 영화 조회                                                           |
| 주요 파라미터  | `period`: `"day"` 또는 `"week"`                                                             |
| 사용 필드 예시 | `id`, `title`, `poster_path`, `vote_average`, `release_date` |

#### Trending + 런타임 정보
```js
GET /trending/movie/{period}
GET /movie/{id}  // 각 영화별 runtime 보강
```

| 항목    | 내용                                                    |
| ------- | ------------------------------------------------------- |
| 사용 함수 | `fetchTrendingMoviesWithRuntime(period)`                |
| 목적    | 트렌딩 영화 카드에 `runtime`까지 함께 보여주기                |
| 동작    | 트렌딩 목록 조회 후 각 영화에 대해 `/movie/{id}` 호출 → `runtime` 병합 |
| 추가 필드 | `runtime` (실패 시 `null`)                                 |

### 1-3 Upcoming 섹션 – 개봉 예정작
```js
GET /discover/movie
  ?region=KR
  &sort_by=popularity.desc
  &primary_release_date.gte={오늘}
  &with_original_language=ko
  &page=1

```

| 항목       | 내용                                                                                          |
| ---------- | --------------------------------------------------------------------------------------------- |
| 사용 함수    | `fetchUpcomingMovies()`                                                                       |
| 목적       | 오늘 이후 개봉 예정인 한국어 영화 중심 목록 조회                                                     |
| 주요 파라미터  | `region`, `sort_by`, `primary_release_date.gte`, `with_original_language="ko"`, `page`      |
| 사용 필드 예시 | `id`, `title`, `release_date`, `poster_path`, `vote_average`   |

### 1-4 Now Playing 섹션 – 현재 상영작
```js
GET /movie/now_playing
  ?region=KR
  &page={page}

```

| 항목         | 내용                                                                            |
| ------------ | ------------------------------------------------------------------------------- |
| 사용 함수      | `fetchNowPlayingMovies(page)`                                                    |
| 목적         | 현재 상영 중인 영화 목록 조회 (2개의 페이지 나열)                                     |
| 주요 파라미터    | `region`, `page`                                                                |
| 사용 필드 예시   | `id`, `title`, `release_date`, `poster_path`, `vote_average` |

#### Now Playing + 트레일러
```js
GET /movie/now_playing
GET /movie/{id}/videos

```

| 항목      | 내용                                                                                      |
| --------- | ----------------------------------------------------------------------------------------- |
| 사용 함수   | `fetchNowPlayingWithTrailers(page)`                                                       |
| 목적      | 현재 상영작 중 트레일러가 있는 영화만 필터링하여 카드에 `trailerUrl` 추가                           |
| 동작      | `fetchNowPlayingMovies` → 각 영화별 `getBestTrailerUrl(id)` 호출 → `trailerUrl` 없는 영화 제외 |
| 추가 필드   | `trailerUrl`: `https://www.youtube.com/embed/{key}?autoplay=1&mute=1`                     |


