# 제품 연구 실행 과제

기준일: 2026-09-20. P0/P1/P2는 이 연구 안의 제안 순서다. 기존 승인된 버그 수정·편집 정책·릴리스 순서를 바꾸지 않는다. 이슈의 최신 본문·댓글을 우선한다.

| 이슈 | 우선순위 제안 | 과제 | 등록 시 상태 |
| --- | --- | --- | --- |
| [PR-01](https://github.com/barocss/barocss-editor/issues/289) | P0 | 첫 고객군·핵심 업무 시나리오와 성공 지표 검증 | 제안·미착수 |
| [PR-02](https://github.com/barocss/barocss-editor/issues/290) | P1 | 네 제품의 자료를 업무 단위로 묶는 프로젝트 공간 | 제안·미착수 |
| [PR-03](https://github.com/barocss/barocss-editor/issues/291) | P1 | Note→Site 사본의 원본 버전 추적과 안전한 갱신 | 제안·미착수 |
| [PR-04](https://github.com/barocss/barocss-editor/issues/292) | P1 | Note→Word→Slides의 제한된 업무 변환 시제품 | 제안·미착수 |
| [PR-05](https://github.com/barocss/barocss-editor/issues/293) | P2 | 제품 간 브랜드·업무 템플릿의 공통 계약 검증 | 제안·미착수 |
| [PR-06](https://github.com/barocss/barocss-editor/issues/294) | P1 | 공개 SDK의 지원 범위와 개발자 도입 경로 정리 | 제안·미착수 |
| [PR-07](https://github.com/barocss/barocss-editor/issues/295) | P2 | 새 제품군·연동·기능 모듈의 투자 판단 기준 수립 | 제안·미착수 |
| [PR-08](https://github.com/barocss/barocss-editor/issues/296) | P0 | 오픈소스·클라우드·내부 설치의 유료 가치와 비용 모델 검증 | 제안·미착수 |
| [PR-09](https://github.com/barocss/barocss-editor/issues/297) | P1 | 제품 간 업무 완료·반복 사용을 측정하는 최소 계측 | 제안·미착수 |

## 권장 순서

1. PR-01에서 고객·업무·비교 기준을 정한다. PR-06 공개 범위 조사와 PR-08 사업 가설·비용표 준비도 가능하다.
2. PR-02 프로젝트 공간과 PR-03 출처/갱신의 작은 시제품을 검토한다. PR-09의 지표를 붙여 효과를 관찰한다.
3. PR-04의 제한된 변환을 기존 #273 계약 위에 구현한다. 품질과 시간 절감을 함께 검증한다.
4. PR-05 공통 브랜드와 PR-07 제품군 확장은 앞선 고객 증거로 범위를 정한다.

## 의존 관계

- PR-01 → PR-02·PR-04·PR-08·PR-09의 고객/지표 결정.
- PR-03 → PR-04의 출처 버전 계약. PR-03은 기존 Note→Site 경로만 확장한다.
- #262/#265/#271/#272/#273 → 관련 편집 적용 계약. 기존 구현과 중복 개발하지 않는다.
- 기존 WP-05/06/07 → 팀 서버·권한·공유·게시. 로컬 시제품을 팀 서비스 출시로 표시하지 않는다.
- PR-06 ↔ PR-08 → 공개 범위와 유료 가치. 서로의 조사 준비를 막는 순환 선행 조건은 아니다.
- PR-01·PR-08 → PR-07의 투자 판단. 새 제품 코드는 채택 결정 이후다.

## 다음 행동

첫 실행은 [PR-01](https://github.com/barocss/barocss-editor/issues/289)의 세 고객 후보 비교표와 인터뷰·실험 양식 작성이다. 외부 참여가 필요한 인수 기준은 증거가 확보될 때까지 열린 상태로 둔다. [PR-06](https://github.com/barocss/barocss-editor/issues/294)의 공개 SDK 목록과 [PR-08](https://github.com/barocss/barocss-editor/issues/296)의 비용 모델 틀은 고객 응답 없이 준비할 수 있다.

이번 회차에서 위 이슈의 구현이나 고객 검증을 완료한 것은 아니다.

## 2026-09-20 연구 준비 업데이트

[첫 고객 검증 계획 v0.1](Customer-Study-Protocol)에 후보 비교, 인터뷰, 합성 과제, 측정·판정, 관찰 양식을 정리했다. PR-01은 연구 준비 진행 상태다. 참여자 0명이며 고객 검증은 미완료다. 다음 독립 준비는 PR-06의 SDK 지원 범위 목록이다.

## 2026-09-20 공개 SDK 조사 업데이트

[공개 SDK 지원 범위](SDK-Support-Inventory)에 31개 npm 버전·공개 경로, 검사 환경, main과 배포 API의 차이를 기록했다. PR-06은 목록 조사 진행 상태다. 고정 npm 버전의 두 저장·재열기 예제 실행과 지원 책임 확정은 남아 있다. 문서 #304/#309/#312와 릴리스 증거 #311을 재사용한다.

## 2026-09-20 사업 모델 준비 업데이트

[유료 가치·비용 모델](Commercial-Model)에 고객별 직접 비용, 공통 비용, 지원 인건비, 최초 설치와 반복 지원을 구분했다. 미확인 값을 0으로 계산하지 않는다. PR-08의 원가·구매자 검증은 미완료다.

## 2026-09-20 Note→Site 조사 업데이트

[출처·새 사본 생성 계약](Note-Site-Provenance)에 저장 revision과 내용 변경의 차이, 두 단계 저장 실패, 복원 후 ID·버전 의미를 정리했다. PR-03은 출처·복구 기반 → 상태·미리보기 → 새 사본 생성 순서로 구현을 제안한다. 코드와 검사 정의를 읽은 결과이며 구현·장애 재현·고객 검증은 미완료다.
