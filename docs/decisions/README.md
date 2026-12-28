# Decisions

Owner 의사결정 로그. 추가만 한다. 한 줄 형식: 날짜 · 결정 · 근거 링크 · Jira 키.

- 2026-12-09 · 매니저 계정 수정·삭제는 본인만 허용하고 남의 계정 요청은 404로 답한다(보안 수정 구현·보안 Jira 생성 Owner 승인) · [매니저 계정 관리 계약](../../contracts/manager-account-management.md) · RPL-465
- 2026-12-09 · Carelog 브랜드색을 Teal로 확정한다(Light #007974, Dark 버튼 글자 #0b1220 on #3cb7ab, 옅은 Teal 면 위 글자는 brand-deep만, 선택 상태 보강은 별도 후속) · [Carelog 브랜드색 계약](../../contracts/carelog-brand-color.md) · RPL-63
- 2026-12-09 · 권한 수정 테스트가 PR CI에서 실제로 돌도록 carelog-be 테스트 목록에 추가하고, 4개 클래스 실행 건수를 검사해 0건·건너뜀이면 실패시킨다 · [carelog-be#75](https://github.com/ranikun-labs/carelog-be/pull/75) · RPL-465
- 2026-12-09 · 매니저 가입은 정식 경로 POST /api/v1/auth/carelog/registration 하나로 하고, 인증 없이 로그인 불가 계정을 만들던 옛 공개 가입 POST /users/managers는 막는다(Owner "막기") · [매니저 계정 관리 계약](../../contracts/manager-account-management.md) · RPL-480
- 2026-12-09 · 고객 카드 요약은 기본 글자 크기에서 1줄 clamp를 유지하되, 글자 확대 시(루트 font-size > 16px) WCAG 1.4.4를 지키도록 줄바꿈한다(Owner "확대 시만 예외", 200%에서 375·480·768 E2E로 검증, Carelog 한정) · [carelog-fe#90](https://github.com/ranikun-labs/carelog-fe/pull/90) · RPL-491
- 2026-12-09 · 매니저 조회 API(GET /users/email/{email}, /users/user-id/{userId})는 본인만 조회하고, 같은 조직의 다른 매니저를 조회하면 404로 답한다(Owner "본인만, 남은 404") · [carelog-be 357cdf1](https://github.com/ranikun-labs/carelog-be/commit/357cdf1) · RPL-476
- 2026-12-28 · Carelog 권한 모델은 "사용자 한 명은 자기 고객만 본다"로 한다. 관리자·공동 담당·담당 이전 같은 여러 직원 공유 기능은 만들지 않고, 기관은 내부 구분으로만 둔다. 권한은 서버가 판단하고, 플랫폼 운영자는 고객 데이터를 볼 수 없다(Owner "내 고객만") · RPL-658 Jira 코멘트 13171 · RPL-658
