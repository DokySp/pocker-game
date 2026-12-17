# Frontier Hold'em (가제) — 입력 및 조작 매핑 (Controls)

> **문서 성격:** PC(게임패드, 키보드 및 마우스)와 모바일(터치)의 입력 장치별 상세 키 매핑 및 브라우저 예약 키 처리 기준을 정의합니다.  
> **관련 문서:** [REQUIREMENTS.md](file:///c:/Users/uhug/Projects/frontier-poker/REQUIREMENTS.md), [CONSTRAINTS.md](file:///c:/Users/uhug/Projects/frontier-poker/CONSTRAINTS.md)

---

## 1. 입력 우선순위 원칙

- 원작(*레드 데드 리뎀션 2* 서부 포커) 기준 **게임패드 명령어와 키보드 및 마우스 키를 그대로 지원하는 것을 우선 목표**로 합니다.
- PlayStation, Xbox, 일반 표준 게임패드(W3C Gamepad API `standard` 매핑)를 동일하게 지원합니다.
- 모바일 웹 브라우저 사용자를 위한 터치 조작을 함께 지원합니다.

---

## 2. 입력 장치별 조작 매핑

| 동작 | PlayStation | Xbox | 일반 표준 패드 (W3C Standard) | PC (키보드 및 마우스) | 모바일 터치 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **내 카드 보기** | `L2` 길게 누르기 | `LT` 길게 누르기 | `Button 6` (좌측 트리거) 길게 누르기 | `LMB` 길게 누르기 | 카드 영역 길게 누르기 |
| **보드 보기** | `R2` 길게 누르기 | `RT` 길게 누르기 | `Button 7` (우측 트리거) 길게 누르기 | `Space` | 보드 영역 길게 누르기 / 탭 |
| **족보 확인** | `L3` (왼쪽 스틱 클릭) | `LS` (왼쪽 스틱 클릭) | `Button 10` (왼쪽 스틱 클릭) | `H` 길게 누르기 | 족보 아이콘 탭 |
| **베팅 및 레이즈 금액 조절** | `L-Stick ↑↓` | `LS ↑↓` | `Axis 1` (왼쪽 스틱 상하) | `↑` / `↓` | 슬라이더 및 배수 버튼(`최소`, `절반`, `팟`, `올인`) |
| **체크 / 콜 / 베팅 및 레이즈 확정** | `×` | `A` | `Button 0` (하단 버튼) | `Enter` | 메인 액션 버튼 탭 |
| **폴드** | `□` | `X` | `Button 2` (좌측 버튼) | `F` | 폴드 버튼 탭 |
| **건너뛰기** | `R1` | `RB` | `Button 5` (우측 범퍼) | `Tab` | 건너뛰기 버튼 탭 |
| **자동 체크/폴드** | `D-Pad` | `D-Pad` | `Button 12~15` (방향 패드) | `A` | 자동 체크/폴드 토글 |
| **테이블 나가기** | `○` | `B` | `Button 1` (우측 버튼) | `Backspace` | 나가기 버튼 탭 |
| **수동 카메라 전환 *(유지 여부 미확정)*** | 미지정 *(미확정)* | 미지정 *(미확정)* | 미지정 *(미확정)* | `Mouse Right` / `L ALT` | 좌우 스와이프 / 아이콘 탭 |

---

## 3. 웹 브라우저 예약 키 가로채기 기준

| 대상 입력 | 처리 방식 | 브라우저별 제약 |
| :--- | :--- | :--- |
| **`Tab`, `Space`, `↑`, `↓`, `Backspace`** | `keydown` 이벤트에서 `event.preventDefault()`로 포커스 이동 및 스크롤 등 기본 동작 차단 | 모든 주요 브라우저에서 일반 창 모드 포함 정상 동작 (`Alt + Tab`, `Ctrl + Tab` 조합은 일반 창 모드에서 차단 불가) |
| **`Mouse Right`** *(수동 카메라 전환 유지 시)* | `contextmenu` 이벤트에서 `event.preventDefault()`로 우클릭 메뉴 차단 | 모든 주요 브라우저에서 정상 동작 |
| **`L ALT` (`AltLeft`)** *(수동 카메라 전환 유지 시)* | `keydown` 및 `keyup` 이벤트에서 `event.preventDefault()` 호출 | Chrome, Edge에서 단독 `Alt` 메뉴 포커스 이동 차단 가능. Windows Firefox에서는 접근성 정책상 웹 코드만으로 완전 차단 불가 |
| **전체화면 예약 키 잠금 (`Keyboard Lock API`)** | `HTTPS` 환경의 사용자 제스처 전체화면 진입 시 `navigator.keyboard.lock()` 추가 적용 | Chromium 계열 데스크톱 브라우저(Chrome, Edge 등) 지원, Firefox 및 Safari 미지원. `Ctrl + Alt + Del` 등 OS 핵심 단축키는 잠금 불가 |
