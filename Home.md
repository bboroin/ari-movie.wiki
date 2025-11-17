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

## 트레일러 선택 로직 (videos.js)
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