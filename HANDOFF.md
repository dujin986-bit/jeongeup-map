# 정읍 지금 — 인수인계 (v219, 2026-12-20)

## 규칙
- 사용자가 "작업해"라고 할 때만 코드 변경(위임 시 예외). 답변은 짧게, 폰 기준.
- 비밀키(Supabase secret/service_role, VAPID, WEBHOOK_SECRET)는 절대 요청·저장 금지. 공개 저장소, anon 키만.
- 큰 작업 전 `backup/<날짜>-<이름>` 브랜치 push.
- 커밋 트레일러: `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` / `Claude-Session: https://claude.ai/code/session_012AGESfu7LHFkmW1333Wfq6`
- 링크는 항상 완전한 URL(`?t=버전`) + 번호 매긴 테스트 순서.

## 배포
`/tmp/bump.py N`(index.html의 style/data/app `?v=`, `>vN<`, sw.js `jeongeup-vN`, admin.html data.js, app.js mp3 `?v=`) → `node --check app.js` → commit → `git -c push.negotiate=true push origin HEAD:main` → 약 50초 후 라이브 확인.

## 이번 세션(v208~v211) 어르신 우선 개편
- v208: 지도 기본 2D·북쪽 고정(회전/기울임 비활성, 나침반 제거). "입체로 보기" 버튼으로 3D 선택 가능(localStorage view2d).
- v209: 글씨·버튼 키움(칩 15px, 지도 버튼 44px 등).
- v210: 접속자 수는 5명 이상일 때만 표시.
- v211: 채팅 버튼 줄바꿈 수정, 맛집 알림 문구 단축.
- v212: 상단 "제보 N" → "📋 소식 N". v213: 채팅 버튼 화살표 잘림 수정.
- v214: 가게·관공서 팝업의 전화·길찾기·닫기 버튼 44px(CSS만). 확인 브라우저에 마커가 안 떠서 라이브 팝업은 미검증.
- v215: 아래 시트 맨 위에 큰 버튼 3개(제보하기→핀 고르기 시작·맛집 추천·지금 소식). 라이브 확인 완료. 주의: 확인 브라우저는 서비스워커 캐시 때문에 구버전이 보일 수 있음(캐시 삭제 후 새로고침).
- v216: 서버 불안정 안내 배너(#srv-banner, 보고 목록 2회 연속 실패 시). 🔠 글씨 크게(body.bigtext, localStorage bigtext). v218: 지도 오른쪽 버튼 줄을 머리글 아래로 내림, 폰(≤480px)에서 소리·알림 지도버튼 숨김(더보기 줄에 칩 있음). v219: 입체/평면 버튼도 폰에서는 더보기 줄 칩(#v3d-chip)으로 이동.
- 백업: `backup/2026-12-19-before-senior-ui`, `backup/2026-12-19-v211`.

## 남은 일
- 4단계: 가게 팝업에서 전화·길찾기 맨 위, 뒤로가기·도움말 크게.
- 가게용 QR 포스터, "오늘의 정읍" 공유카드, "서버 점검 중" 안내 배너(Supabase 503 대비).
- 사용자 정리: 테스트 공지/제보/의견 삭제, `sql/visits.sql` 실행 여부 확인.

## 주의
- Supabase `notify_err` 테이블 삭제 금지. `food_votes` 쓰기는 `food_judge` RPC로만.
- 2026-11-25 관리자 먹통은 Supabase 플랫폼 장애(PGRST002)였음, 코드 문제 아님.
