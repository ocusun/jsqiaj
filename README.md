# JSQI v3.1 — 서비스 품질 인증 심사 시스템 (전국 확장형 · mirjournal)

기존 `ocusun/jsqiaj` (JSQI v2.0, 커밋 `0dbb9df`)를 기반으로 **전국 17개 시·도 계층형 지역 선택**, **에디토리얼 가이드급 UI**, **감사 추적 거버넌스**, **독립 심사원 리워드 체계**, **하이브리드 현장 증빙 사진 시스템**을 통합한 단일 파일(`index.html`) 오프라인 지원 웹 애플리케이션입니다.

## 1. v3.1 주요 업데이트

- **전국 계층형 지역 구분 (`시·도` → `시·군·구` → `상세 읍·면·동/상권`)**:
  - 1차 드롭다운: 대한민국 전체 17개 시·도(`서울특별시`, `부산광역시`, `대구광역시`, `인천광역시`, `광주광역시`, `대전광역시`, `울산광역시`, `세종특별자치시`, `경기도`, `강원특별자치도`, `충청북도`, `충청남도`, `전북특별자치도`, `전라남도`, `경상북도`, `경상남도`, `제주특별자치도`).
  - 2차 드롭다운: 선택된 시·도에 맞춘 실제 시·군·구 목록 자동 연동.
  - 3차 선택 입력: 상세 읍·면·동 또는 상권 자유 입력 (`예: 하효동 · 표선면 · 성수동`).
  - `제주특별자치도` 선택 시 주요 읍·면·동 빠른 선택 칩(`서귀포시`: 하효동·표선면·남원읍·성산읍·안덕면·중문·대정읍·서귀동 / `제주시`: 애월읍·구좌읍·한림읍·조천읍·우도면·노형동·연동·이도동) 지원.
  - 기본값: `제주특별자치도` → `서귀포시`, 매장명 플레이스홀더: `예: 테라로사 서귀포점` (실제 평가 결과와 무관한 예시 표기).
- **기존 v3.0 전체 기능 보존**:
  - 5대 독립 심사 원칙 배너 및 헌장 모달, 고유 심사 번호(`JSQI-2026-XXXX`), 이해충돌 없음 서약 체크박스(미체크 시 제출 비활성화).
  - 5대 핵심 결격 사유(Red-Line Gate) 및 증빙 메모란.
  - 100점 가중 BARS 5대 부문(20/25/30/15/10점), ±10점 교차 검증 편차 자동 감지(`재심사 권고`).
  - 하이브리드 현장 증빙 사진(필수 4종 + 조건부 1종), 익명성·개인정보 보호 배너, 브라우저 자동 압축 및 `localStorage` 폴백.
  - 독립 심사원 리워드 모의 정산(점수 무관 중립 원칙, 기본 `+10,000 P` / 정밀 소견 `+2,000 P` / ±8점 교차 검증 `+3,000 P` / 결격 증빙 `+2,000 P`, 누락·미서약 시 지급 보류).
  - SVG 레이더 차트 + 인쇄용 공식 리포트 카드(`window.print()`) + JSON 내보내기.

## 2. 기존 `GAS_URL` 호환성

기존 `GAS_URL` 엔드포인트를 그대로 유지하며, 하위 호환성을 위해 결합 문자열 `region`과 구조화 필드를 함께 전송합니다.

- **기존 유지 필드**: `storeName`, `region`(예: `"제주특별자치도 서귀포시 하효동"`), `reviewer`, `visit`, `critical`, `s1`~`s5`, `total`, `grade`
- **v3.1 확장 필드**: `version`(`"3.1"`), `sido`, `sigungu`, `regionDetail`, `auditId`, `visitDate`, `timeSlot`, `receiptChecked`, `receiptNote`, `conflictDeclared`, `criticalItems`, `criticalNotes`, `rawS1`~`rawS5`, `firstVisitScore`, `variance`, `reinspectionFlag`, `strengths`, `improvements`, `summaryComment`, `inspectorRewardEstimate`, `rewardEligibility`, `rewardBreakdown`, `inspectorTier`, `photoEvidenceCount`, `requiredPhotosComplete`, `conditionalPhotoRequired`, `conditionalPhotosAttached`, `condPhotoMemo`, `photoEvidenceMeta`

## 3. GitHub Pages (`ocusun/jsqiaj`) 반영 방법

1. 압축을 해제해 `index.html`과 `README.md`를 확인합니다.
2. `https://github.com/ocusun/jsqiaj` 저장소의 `main` 브랜치에서 `index.html`을 업로드/교체(또는 `git push`)합니다.
3. **Settings → Pages**(`main` / `/ (root)`)에서 몇 분 내 `https://ocusun.github.io/jsqiaj/`에 자동 반영됩니다.
