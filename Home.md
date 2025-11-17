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

## 메인(Home) 페이지
## 상세(Detail) 페이지
## 검색(Search) 페이지
## 장르(Genre) 페이지