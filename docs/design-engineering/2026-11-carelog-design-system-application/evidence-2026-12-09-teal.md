# Teal 브랜드색 측정 근거 (2026-12-09)

> 비정본 근거 보존 문서. 정본은 [`contracts/carelog-brand-color.md`](../../../contracts/carelog-brand-color.md)다. Jira RPL-63.

## 측정 방식 구분

### (A) 렌더 실측

- 대상: `carelog-fe` dev `606d3be`, `pnpm build:e2e` 빌드(테스트 fixture, 실데이터 없음).
- 방법: Playwright computed style.
- 화면 9종: 홈(주간 일정), 고객 목록, 고객 상세, 고객 추가, 고객 수정, 일정 입력, 후속 업무, 설정(계정), AI 어시스턴트.
- 오류 상태 2종: 고객 추가, 일정 폼.
- 조건: Light/Dark x 모바일 390x844 / 데스크톱 1280x800.
- "52건"은 화면 x 테마 x 뷰포트 조합의 측정 실행 횟수이며 요소 개수가 아니다.
- 결과: 글자 대비 FAIL 0, 기준 +0.3 이내 0.

### (B) 토큰 계산

아래 요소별 표의 hex 쌍에서 직접 계산한 값이다.

### (C) 기존 재사용

공개·인증 오류 화면 Light/Dark의 기존 측정 결과를 재사용했다. FAIL 0.

## 요소별 대비

| 요소 | Light | Dark |
| --- | --- | --- |
| 기본 CTA 글자 | 5.27 | 7.63 |
| CTA 면 vs 배경 | 4.78 · 5.27 | 7.70 · 6.89 |
| 보조 버튼·선택 글자 (brand-deep on brand-subtle) | 6.29 | 9.53 |
| 브랜드 링크 | 6.74 · 7.43 | 12.43 · 11.12 |
| 입력 테두리 | 3.86 | 4.76 |
| 오류 글자 | `#c42336` on `#fff` 5.77 | `#ff8a95` on `#1a1d21` 7.51 |
| 포커스 링 | 4.78 · 5.27 · 4.46 | 7.70 · 6.89 · 5.91 |
| 비활성 버튼 (opacity .5) | 2.14 (면제) | 2.86 (면제) |

## 선택 상태 시각 구분 (후속 과제의 입력)

| 항목 | Light | Dark |
| --- | --- | --- |
| 선택 면 brand-subtle vs 주변 배경 | 1.07 (`#f2f4f6`) · 1.18 (`#fff`) | 1.30 (`#0f1114`) · 1.17 (`#1a1d21`) |
| 선택 글자 brand-deep vs 비선택 글자 text-secondary (명도 대비) | 1.04 (`#00605c` vs `#4e5968`) | 1.26 (`#8fe0d6` vs `#b4bcc5`) |

- 색 외 시각 단서는 아이콘 선 굵기 2.5 vs 2뿐이다 (`SideNavigationRail.tsx`).
- `aria-current`는 있으나 시각 구분은 주로 색에 의존한다.
- WCAG 1.4.1(색만으로 정보 전달, Level A) 위반 가능성이 있고, 1.4.11 면 대비는 미달이다.
- 스크린샷 확인: 데스크톱 레일 선택 항목, 모바일 Dark 하단 탭 선택 항목.
- 판정: 필수 기준 위반 가능성 높음. 선택적 개선이 아니며 별도 후속 업무로 우선 처리한다.

## NOT_RUN

- hover·active 상태
- loading·스켈레톤
- customer-import, handoff, review-detail, event-detail 화면
- 설정 UI로 테마 전환하는 경로 (`e2e/theme-mode.spec.ts`가 별도 검증)
- 서버 오류 배너
- design-system 검사표 인용
