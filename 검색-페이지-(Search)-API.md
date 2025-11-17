### 검색 페이지 – 영화 검색
```js
GET /search/movie
  ?region=KR
  &include_adult=false
  &query={query}
  &page={page}
```

| 항목         | 내용                                                                                          |
| ------------ | --------------------------------------------------------------------------------------------- |
| 사용 함수      | `searchMovies(query, page)`                                                                     |
| 목적         | 검색어 기반 영화 검색 + 페이지네이션                                                               |
| 주요 파라미터    | `region`, `include_adult=false`, `query`, `page`                                              |
| 빈 검색 처리    | `query`가 빈 문자열/공백이면 `{ results: [], page: 1, total_pages: 0, total_results: 0 }` 직접 반환 |
| 사용 필드 예시   | `id`, `title`, `poster_path`, `vote_average`, `release_date`     |
