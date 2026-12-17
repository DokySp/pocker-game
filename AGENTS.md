# Frontier Hold'em (가제) — 에이전트 개발 루프 지침 (AGENTS)

> [!NOTE]
> **문서 상태: 작성 대기 (선행 문서 완료 후 작성)**
>
> 본 문서는 제약 조건, 요구사항, 조작 매핑, 아키텍처 설계, 실구현 스펙 및 [PLAN.md](file:///c:/Users/uhug/Projects/frontier-poker/PLAN.md)가 모두 완성된 뒤 최종 작성합니다.

---

## 1. 현재 확정된 기본 원칙

- 구현 기준 문서는 [CONSTRAINTS.md](file:///c:/Users/uhug/Projects/frontier-poker/CONSTRAINTS.md), [REQUIREMENTS.md](file:///c:/Users/uhug/Projects/frontier-poker/REQUIREMENTS.md), [CONTROLS.md](file:///c:/Users/uhug/Projects/frontier-poker/CONTROLS.md) 및 추후 작성할 아키텍처 문서, 실구현 스펙 문서, [PLAN.md](file:///c:/Users/uhug/Projects/frontier-poker/PLAN.md)를 따릅니다.
- [SPEC.md](file:///c:/Users/uhug/Projects/frontier-poker/SPEC.md)는 레거시 참고 문서이므로 에이전트 개발 루프의 입력 컨텍스트나 구현 기준으로 사용하지 않습니다.

---

## 2. 추후 작성 예정 항목

선행 문서가 확정되면 아래 내용을 본 문서에 채웁니다.

- 최종 문서 목록과 충돌 시 우선순위
- 에이전트 루프 1회 작업 단위 및 종료 조건
- 작업 전후 필수 실행 검증 명령(테스트, 타입체크, 빌드 등)
- 범위 이탈 금지 규칙 및 [PLAN.md](file:///c:/Users/uhug/Projects/frontier-poker/PLAN.md) 상태 갱신 규칙
