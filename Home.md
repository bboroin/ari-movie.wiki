# TMDB API 설계 정리

## 공통 클라이언트 (`client.js`)

**기본 설정**

- `BASE_URL`: https://api.themoviedb.org/3  
- `LANGUAGE`: ko-KR  
- `REGION`: KR  
- 인증: `Authorization: Bearer {VITE_TMDB_API_KEY}`
- 기본 헤더: `accept: application/json`

**함수**

- `buildUrl(path, params)`
  - BASE_URL + path 조합
  - `language=ko-KR` 자동 포함
  - null/빈 값 제외 처리

- `get(path, params)`
  - fetch GET 요청
  - 에러 시: `TMDB {path} {status} {statusText}`
  - 응답 JSON 반환

## 트레일러 선택 로직 (`videos.js`)
```js
GET /movie/{movieId}/videos
```
- 사용 함수 : getBestTrailerUrl(movieId)
- 응답 사용 필드 : results[].site, type, official, published_at, key

**선택 기준 (`pickBestTrailer`)**

1. **YouTube만 사용**
    - `videos.filter(v => v.site === "YouTube")`
2. **우선순위 가중치**
    - `official === true` → +2점
    - `type === "Trailer"` → +2점
    - `type === "Teaser"` → +1점
3. **동일 가중치일 경우**
    - `published_at`이 더 최신인 영상 우선
4. **최종 URL**
    - `https://www.youtube.com/embed/{key}?autoplay=1&mute=1`

## 장르 관련 로직 (`genres.js`)
**장르 맵 – id → 이름 매핑**
```js
GET /genre/movie/list?language=ko
```

| 항목        | 내용                                                    |
| ----------- | ------------------------------------------------------- |
| 사용 함수     | `fetchGenreMap()`                                       |
| 목적        | `genre_id`를 한글 장르명으로 변환하기 위한 매핑 객체 생성         |
| 반환 형태     | `{ [id: number]: string }` (예: `{ 28: "액션", ... }`)     |
| 사용 위치 예 | 장르 태그, 필터 바, 카드 하단 장르 표시 등                          |


**장르 리스트 페이지**
```js
GET /discover/movie
  ?with_genres={ids}
  &include_adult=false
  &page={page}
  &sort_by={sortBy}
  &release_date.lte={오늘}
  [&vote_count.gte=100] // 평점순 정렬 시에만
```

| 항목            | 내용                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------- |
| 사용 함수         | `discoverByGenres(genres, page, sortBy, mode)`                                                    |
| 목적            | 선택한 장르 조합에 맞는 영화 리스트 조회 + 정렬 + 페이지네이션                                           |
| `genres` 타입     | 배열 또는 단일 값 (number 또는 string)                                                             |
| `mode`          | `"and"` → `with_genres="1,2,3"` (모든 장르 포함) |
| 정렬 옵션         | `sortBy` (기본값: `DEFAULT_SERVER_SORT`)                                                           |
| 개봉 필터         | `release_date.lte=today` → 이미 개봉한 영화만                                                        |
| 평점 정렬 보정      | `sortBy`가 `vote_average.` 로 시작하면 `vote_count.gte=100` 자동 추가                                |
