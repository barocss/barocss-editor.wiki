# 제품 연결·사업 가설과 결정 기록

## 제안하는 제품 약속

**하나의 업무 자료를 작성하고, 여러 결과물로 재사용하며, 원본 변경과 결과물의 상태를 확인하는 오피스.** 고객 검증 전 문장이다.

| 제품 | 업무에서 맡는 역할 제안 | 다음 연결 |
| --- | --- | --- |
| Note | 근거·메모·초안 수집 | Word 본문 또는 Site 사본 |
| Word | 검토할 제안·보고 문서 작성 | Slides 초안과 근거 문서 |
| Slides | 핵심 내용 설명·발표 | 원본 문서로 돌아가기 |
| Site | 선택한 내용의 외부 안내·게시 | 편집 초안과 게시 버전 구분 |
| 공통 공간 | 같은 업무의 자료와 상태 찾기 | 문서 ID·출처·버전·권한 유지 |

네 제품을 매번 모두 쓰도록 강제하지 않는다. Note→Site처럼 짧은 흐름부터 효용을 검증한다. 참조는 원본을 여는 연결, 사본은 독립 문서, 갱신은 새 결과를 확인해 받는 동작이다. 이 셋을 같은 단어로 표시하지 않는다.

## 사업 방향의 초기 가설

공개 SDK의 가치는 통합·확장·학습에 둔다. 클라우드의 후보 가치는 운영 대행과 팀 업무에 둔다. 내부 설치의 후보 가치는 통제 가능한 배포·업데이트·복원·지원에 둔다. 같은 코드를 세 번 만드는 비용을 피하려면 기존 공통 배포 계약을 유지해야 한다.

고객별 요구는 설정→기존 기능 조합→버전 있는 모듈→플랫폼 변경 순서로 검토한다. 새 제품군은 고객 증거·기존 제품과의 연결·유지 비용·지불 이유를 확인한 뒤 채택한다. 가격과 상용 라이선스는 미확정이다.

## 결정 장부

| ID | 질문/원칙 | 상태 | 근거·논의 | 후속 |
| --- | --- | --- | --- | --- |
| EXISTING-01 | SaaS·내부 설치 동시 출시 | 기존 결정 유지 | [WP 계획](https://github.com/barocss/barocss-editor/blob/3b839784acede56018a42303f4066d3cf233f062/docs/specs/wonffice-platform-delivery.md) | PR-08이 사업 검증을 보완 |
| EXISTING-02 | 네 제품 모델과 공통 workspace 경계 유지 | 기존 설계 유지 | [workspace 설계](https://github.com/barocss/barocss-editor/blob/3b839784acede56018a42303f4066d3cf233f062/docs/specs/office-workspace.md) | PR-02~05 |
| DEC-01 | 첫 고객과 반복 업무 | 제안·미결정 | [Discussion #287](https://github.com/barocss/barocss-editor/discussions/287) | PR-01·02·04·09 |
| DEC-02 | 공개 SDK와 유료 서비스의 경계 | 제안·미결정 | [Discussion #288](https://github.com/barocss/barocss-editor/discussions/288) | PR-06·08 |
| DEC-03 | 다음 제품군/연동 후보 | 조사 대기 | [PR-07](https://github.com/barocss/barocss-editor/issues/295) | 채택 시 구현 이슈 분리 |

결정할 때 날짜, 결정자, 선택안, 반대 근거, 적용 이슈, 재검토 조건을 추가한다. 토론 글 생성이나 의견 수를 승인으로 간주하지 않는다. 실제 선택의 근거를 남긴다.
