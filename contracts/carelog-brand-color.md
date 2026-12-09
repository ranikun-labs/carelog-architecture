# Carelog Brand Color Contract

| Contract posture | Value |
| --- | --- |
| Status | Accepted |
| Decision | 2026-12-09, Owner 직접 결정 |
| Jira | RPL-63 |
| Owner | Carelog Product Main |
| Scope | Carelog 브랜드색(Teal) 토큰 값과 라이트·다크 사용 규칙 |
| Implementation reference | `carelog-fe` dev `606d3be41579c2bcfb9f9530b0e96684c76e685d` (이 계약의 값과 변경 없이 일치) |
| 측정 근거 | [evidence-2026-12-09-teal.md](../docs/design-engineering/2026-11-carelog-design-system-application/evidence-2026-12-09-teal.md) |

## 목적

Carelog 브랜드색을 Teal로 확정하고, 글자·면·포커스 위에서 접근성 대비 기준을 지키는 사용 규칙을 정본으로 고정한다. 구현(`carelog-fe`)과 후속 화면 작업이 같은 값과 금지 조합을 참조하게 한다.

## Owner 결정 (2026-12-09)

1. Carelog 브랜드색은 Teal로 확정한다. Light 기본값은 `#007974`를 유지한다.
2. Dark에서 Teal 위 글자색은 `#0b1220`을 채택한다. 실제 배경 `#3cb7ab`와의 대비 충족을 전제로 한다.
3. 선택 상태 시각 구분 보강은 별도 후속으로 한다. 필수 접근성 기준 위반이 확인되면 선택적 개선으로 분류하지 않는다(근거는 evidence 문서).

기존 디자인 LOCK 해제와 반경 16/10 승인(2026-11-24)은 유지한다.

## 토큰

| 토큰 | Light | Dark |
| --- | --- | --- |
| primary | `#007974` | `#3cb7ab` |
| primary-foreground | `#ffffff` | `#0b1220` |
| brand-deep | `#00605c` | `#8fe0d6` |
| brand-subtle | `#d9f1ef` | `#0f2e2c` |
| ring | primary와 같음 | primary와 같음 |
| brand-border | 미확정 (`#9fcfcb` 후보) | 미확정 (`#2a6b65` 후보) |

`brand-border`는 이번 결정 범위 밖이며 확정되지 않았다. 후보 값을 구현 기준으로 쓰지 않는다.

## 대비 기준

| 대상 | 기준 |
| --- | --- |
| 일반 텍스트 | 4.5:1 이상 |
| 큰 텍스트 | 3:1 이상 |
| UI 구성요소·포커스 | 3:1 이상 (WCAG 1.4.11) |

## 사용 규칙

### (a) 기본 버튼

| 테마 | 조합 | 대비 |
| --- | --- | --- |
| Light | `#ffffff` 글자 on `#007974` | 5.27:1 |
| Dark | `#0b1220` 글자 on `#3cb7ab` | 7.63:1 |

### (b) 금지 조합

- Dark에서 `#007974` 배경 + `#0b1220` 글자 금지 (3.55:1).
- Dark에서 흰 글자 on `#3cb7ab` 금지 (2.46:1).

### (c) 옅은 Teal 면(brand-subtle) 위 글자

- brand-subtle 위 글자는 brand-deep만 쓴다 (Light 6.29:1, Dark 9.53:1).
- Light에서 primary(brand strong) 글자 on brand-subtle 금지 (4.46:1, 기준 4.5 미만).

### (d) 포커스 링

- 포커스 링은 primary 2px로 한다. 측정된 최저 대비는 4.46:1이며 기준은 3:1이다.

## 브랜드 근거

- Finance 파랑(`#1d64d8` / `#3182f6`)과 OKLCH 색상각 차이는 Teal 약 70°(Light 70.5°, Dark 72.5°)다. 이전 Blue는 약 25°이고 Dark는 Finance와 같은 `#3182f6`이었다.
- 이전 Blue Dark의 흰 글자는 3.71:1로 기준에 미달했다. 이는 git 이력에서 근사한 값이며 라이브 값은 확인하지 않았다.

## 범위 밖·후속

- 선택 상태 시각 구분 보강: 별도 후속 업무로 우선 처리한다(evidence 문서 참조).
- brand-border 확정.
- hover, active, loading 상태.
