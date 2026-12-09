# 단골방 (dangolbang.kr)

동네 가게를 가운데 두고 사장님과 단골이 모이는 방. 웹은 `docs/` (GitHub Pages, CNAME dangolbang.kr).

- 서버: 가림 Supabase 프로젝트 — `baroka/sql/37_dangolbang.sql`, `38_dangolbang_notify.sql`, `39_dangolbang_web.sql`
- 알림: Edge Function `dangolbang-notify` · 결제 확인: `aliascall-google-verify` (상품 `dangolbang_room_1y`)
- 화면: `index.html`(찾기) · `new.html`(방 만들기) · `room.html?r=`(방 안) · 약관 3종
