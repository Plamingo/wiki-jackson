# `functions/api/[[path]].js` 코드 분석 및 점검 리포트

## 1. 코드 역할 및 동작 흐름 분석

`functions/api/[[path]].js`는 **Cloudflare Pages Functions의 캐치올(Catch-all) 라우트**로, `/api/*`로 들어오는 모든 요청을 Notion 공식 API(`https://api.notion.com`)로 그대로 중계하는 **패스스루(Pass-through) 리버스 프록시**입니다.

1. **CORS 정책 및 Preflight 처리 (17~28줄)**
   - 브라우저에서 교차 출처 요청을 허용하기 위한 `corsHeaders`를 정의합니다.
   - `OPTIONS` 사전 요청은 Notion 서버까지 보내지 않고 즉시 빈 응답(`null`)에 CORS 헤더만 실어 반환합니다.
2. **경로 재작성 (31~34줄)**
   - 요청 URL에서 앞의 `/api` 접두사만 제거하고 쿼리스트링(`url.search`)은 유지합니다.
   - 예: `/api/v1/databases/{id}/query` → `https://api.notion.com/v1/databases/{id}/query`
3. **Notion API 요청 중계 (37~47줄)**
   - 서버 환경변수 `env.NOTION_TOKEN`을 `Authorization: Bearer ...` 헤더에 주입해 API 키가 클라이언트에 노출되지 않도록 합니다.
   - `Notion-Version: 2022-06-28` 헤더를 고정하고, `GET` 이외의 메서드일 때만 요청 본문(`request.text()`)을 전달합니다.
4. **응답 복제 및 CORS 헤더 주입 (51~57줄)**
   - `fetch()`로 받은 원본 `Response`는 헤더가 읽기 전용(immutable)이므로 `new Response(response.body, response)`로 복제한 뒤 CORS 헤더를 덧붙여 반환합니다.

---

## 2. 아키텍처 및 보안 점검 포인트

실제 서비스 적용 전 아래 3가지 사항을 확인하는 것을 권장합니다.

### 1) 보안 (오픈 프록시 위험)
- 현재 `Access-Control-Allow-Origin: "*"`와 모든 메서드(`POST`, `PATCH`, `DELETE`), 모든 Notion 경로가 열려 있습니다.
- **권장 조치:**
  - Notion Integration 권한을 **콘텐츠 읽기(Read content) 전용**으로 유지합니다.
  - 운영 환경에서는 허용 출처(Origin)를 서비스 도메인으로 제한하거나, 허용 경로(`/v1/databases/{id}/query`, `/v1/blocks/{id}/children` 등)를 화이트리스트로 제한하는 것이 안전합니다.

### 2) 현재 `app.js`와의 호환성
- 현재 `app.js`는 `fetch(NOTION_PROXY_URL)`로 단순 `GET` 요청을 보내고, 이미 가공된 게시글 배열(`[{ id, title, category, tags, summary, date, content }]`)을 기대합니다.
- 반면 `[[path]].js`는 Notion API 원본 JSON을 그대로 반환하므로, 추후 아래 두 방식 중 하나로 맞출 필요가 있습니다.
  - **(A안)** `app.js`에서 Notion API 규격(`POST /api/v1/databases/{id}/query` + 블록 조회)에 맞춰 호출 및 파싱하도록 수정
  - **(B안)** 프록시 서버 쪽에서 Notion 응답을 `app.js`가 기대하는 게시글 배열 형태로 가공해 반환

### 3) 엣지 케이스
- `HEAD` 요청이 들어오면 `request.method !== "GET"` 조건에 걸려 `body`를 전달하려다 오류가 발생할 수 있습니다. (`!["GET", "HEAD"].includes(request.method)`로 처리하는 것이 안전)
- Cloudflare Pages 대시보드에 `NOTION_TOKEN` 환경변수가 누락된 경우의 방어 코드가 없어, 미설정 시 Notion API에서 `401 Unauthorized`가 그대로 반환됩니다.
