# Decisions

Owner 의사결정 로그. 추가만 한다. 한 줄 형식: 날짜 · 결정 · 근거 링크 · Jira 키.

- 2026-12-09 · 매니저 계정 수정·삭제는 본인만 허용하고 남의 계정 요청은 404로 답한다(보안 수정 구현·보안 Jira 생성 Owner 승인) · [매니저 계정 관리 계약](../../contracts/manager-account-management.md) · RPL-465
- 2026-12-09 · Carelog 브랜드색을 Teal로 확정한다(Light #007974, Dark 버튼 글자 #0b1220 on #3cb7ab, 옅은 Teal 면 위 글자는 brand-deep만, 선택 상태 보강은 별도 후속) · [Carelog 브랜드색 계약](../../contracts/carelog-brand-color.md) · RPL-63
- 2026-12-09 · 권한 수정 테스트가 PR CI에서 실제로 돌도록 carelog-be 테스트 목록에 추가하고, 4개 클래스 실행 건수를 검사해 0건·건너뜀이면 실패시킨다 · [carelog-be#75](https://github.com/ranikun-labs/carelog-be/pull/75) · RPL-465
- 2026-12-09 · 매니저 가입은 정식 경로 POST /api/v1/auth/carelog/registration 하나로 하고, 인증 없이 로그인 불가 계정을 만들던 옛 공개 가입 POST /users/managers는 막는다(Owner "막기") · [매니저 계정 관리 계약](../../contracts/manager-account-management.md) · RPL-480
- 2026-12-09 · 고객 카드 요약은 기본 글자 크기에서 1줄 clamp를 유지하되, 글자 확대 시(루트 font-size > 16px) WCAG 1.4.4를 지키도록 줄바꿈한다(Owner "확대 시만 예외", 200%에서 375·480·768 E2E로 검증, Carelog 한정) · [carelog-fe#90](https://github.com/ranikun-labs/carelog-fe/pull/90) · RPL-491
- 2026-12-10 · RPL-63은 자동 회귀 통과 후 바로 닫지 않고, Owner 실기기·스크린리더 수동 확인 후 Done 전환한다(Owner "수동 확인 후 닫기") · [RPL-63 체크리스트 코멘트 #11362](https://ranikunlabs.atlassian.net/browse/RPL-63) · RPL-63
- 2026-12-10 · 같은 조직 다른 사용자의 이메일·연락처 노출(GET /users/user-id/{userId}, /users/email/{email})은 출시 전에 본인만 조회·타인 404로 고친다(Owner "출시 전 수정") · [RPL-476](https://ranikunlabs.atlassian.net/browse/RPL-476) · RPL-476
- 2026-12-10 · relation_entries 기반 치료일지 API는 이번 출시 범위가 아니며, 출시 일지는 customer-events 기반으로 한다(Owner "이번 범위 아님") · [RPL-63](https://ranikunlabs.atlassian.net/browse/RPL-63) · RPL-63
- 2026-12-10 · refresh 토큰 해시 저장·재사용 탐지·계정 상태 확인·Gateway 토큰 종류 검사는 베타 실데이터 투입 전 필수로 지금 병렬 착수한다(Owner "베타 실데이터 전 필수, 지금 병렬 착수") · [RPL-452](https://ranikunlabs.atlassian.net/browse/RPL-452) · RPL-452
- 2026-12-22 · Carelog 일정과 일정 생성 멱등 기록은 한 단위로 옮긴다. 고객 생성 멱등 기록은 고객을 옮길 때까지 PostgreSQL에 둔다(Owner 결정 C-1) · [RPL-606 코멘트 12413](https://ranikunlabs.atlassian.net/browse/RPL-606?focusedCommentId=12413) · RPL-606
- 2026-12-22 · 새 저장소 계약 시험을 PR CI 실행 목록과 실행 증거 목록에 넣는다(Owner 결정 C-2) · [RPL-606 코멘트 12413](https://ranikunlabs.atlassian.net/browse/RPL-606?focusedCommentId=12413) · RPL-606
- 2026-12-22 · C-1·C-2 승인 범위는 저장 방식에 한정한다. 데이터 이전·DB Apply·Cutover·기능 활성화·배포·인증 PR 병합 승인이 아니다. 실제 데이터 양은 UNKNOWN이다 · [RPL-606 코멘트 12413](https://ranikunlabs.atlassian.net/browse/RPL-606?focusedCommentId=12413) · RPL-606
- 2026-12-23 · 매니저의 전화번호와 주소는 제품에서 쓰지 않으므로 입력·응답·저장 경로에서 제거한다. 고객의 연락처·주소는 범위 밖이다. 기존 DB 값의 물리 삭제와 파괴적 마이그레이션은 승인하지 않으며, 비밀번호 변경은 공통 Identity가 맡는다(Owner 결정) · [매니저 계정 관리 계약](../../contracts/manager-account-management.md) · RPL-606
