# 디지털 책장 (웹 버전)

나무 선반 위에 책등을 세워 꽂아 보는 개인 책장 웹 앱입니다. Notion `/embed` 블록이나 일반 브라우저에 그대로 띄울 수 있어요.

- **주소**: https://harumana.github.io/digital-bookshelf/
- **원본 소스**: Pickle 미니앱 `디지털 책장`의 `index.html` 한 파일을 그대로 씁니다. (서버가 있으면 Flask 백엔드에 연결하고, 없으면 이 페이지 자체가 브라우저 저장소로 동작)

## 동작

| 항목 | 내용 |
|---|---|
| 첫 화면 | `books.seed.json` (YES24 실측 샘플 10권 — ISBN·쪽수·가로×세로×두께 mm·실제 책등 사진) |
| 내 책장 저장 | **이 브라우저에만** 저장됩니다(`localStorage`: 추가 `bookshelf:added` · 수정 `bookshelf:overlay` · 삭제 `bookshelf:deleted`). 다른 사람의 책장과 섞이지 않아요. |
| 책 추가 | **＋ 책 추가 → 제목 검색** → YES24 검색 결과에서 고르면 표지·책등 사진·쪽수·높이·두께(실측)가 자동으로 채워져 꽂힙니다. 검색이 안 되면 "직접 입력으로 추가"로 제목·저자·출판사·높이·두께·표지 주소를 넣어 꽂을 수 있어요. |
| YES24 검색 | Cloudflare Worker `bookshelf-search` (무상태 프록시, KV 0, HTTP 캐시만) — `https://bookshelf-search.hrmnt8687.workers.dev/search?q=제목`, `/detail?goodsId=`. CORS 공개. |
| 꾹 눌러 순서 이동 | 선반 위 책을 약 300ms 꾹 눌러 같은 선반 안에서 끌어 놓으면 순서가 바뀌고 새로고침해도 유지됩니다. |
| 상세 편집 | 상태(완독·읽는 중·읽고 싶음), 독서 기간(시작일·완독일), 완독 연도, 별점, 메모, 책등/전면 표지, 책 크기(mm), 책등 색, 책등 사진 업로드 |
| 글꼴 | Pretendard (SIL Open Font License 1.1 — `fonts/PretendardVariable.woff2`, `fonts/OFL.txt`) |

## 알림

- 책 데이터는 브라우저마다 따로 저장되므로 기기나 브라우저를 바꾸면 비어 있는 책장에서 시작합니다(내보내기/Notion 자동 동기화는 아직 없음).
- YES24 검색 프록시는 공개 읽기 전용이라 누구나 호출할 수 있고, KV 같은 저장소는 쓰지 않습니다.
