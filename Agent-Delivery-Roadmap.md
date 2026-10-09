# Execute Agent 로드맵

담당: Execute Agent `01a11afc-7406-74b3-af37-53762d18b2a7`  
갱신: 2026-10-09 KST  
범위: Wonffice의 Agent 도구, 인증된 서버 연결, 실행 계약과 해당 검사·운영 문서.

[담당 계약](Agent-Ownership-and-Contracts) · [전체 제품 지도](Product-Delivery-Map) · [운영 모델](Wonffice-Operating-Model)

## 사용자가 승인한 진행 방식

2026-10-09 사용자는 이슈가 끝나면 항상 다음 이슈를 찾고, 필요한 이슈가 없으면 로드맵에 따라 직접 만들고, 이 Wiki의 로드맵을 직접 관리하면서 진행하라고 지시했다. Planner에는 새로 만든 이슈를 간단히 알린다. 단계마다 구체적인 결과물과 완료 기준을 기록한다.

Execute Agent는 자신의 범위에서 다음 작업을 선택·생성·구현·검증한다. 일반적인 다음 이슈 배정이나 기술 ACK를 기다리지 않는다. 기존 이슈가 같은 결과물을 담당하면 그 이슈를 재사용한다. 전체 제품 방향·다른 담당의 파일·공유 자원 순서·출시의 충돌은 Planner와 조정한다. Integration은 local develop, 공통 설정·package·lock·정책, API/privatePG/JWKS/browser를 계속 단독으로 직렬 관리한다.

완료는 원래 이슈의 완료 기준과 실제 증거로 판정한다. 소스 후보가 끝났지만 통합 검사가 남은 이슈는 열린 상태로 유지한다. 그 사이 독립된 준비 작업이 있으면 파일과 의존성을 확인한 뒤 진행한다. 할당량을 채우기 위한 이슈, 연구 재개, 중복 저장소·권한 엔진·검증 엔진은 만들지 않는다.

## 최종적으로 사용자가 받을 결과

사용자는 하나의 Note 업무에서 요청과 원본을 지정하고, Agent가 낸 제안을 검토하고, 명시적으로 수락한 변경을 저장한 뒤 같은 결과를 다시 열 수 있어야 한다. 스키마를 사용하는 업무에서는 실제 문서의 정확한 핀과 정의가 모든 단계에서 유지돼야 한다.

Agent는 같은 인증된 Schema Server를 통해 원본과 정의를 읽고, 허용된 선언형 정의를 등록하고, 현재 원본·후보를 구조 검사하고, 허용된 스키마 채택을 요청한다. 서버의 현재 권한과 revision/CAS가 효과를 결정한다. 제안, 구조 검사 통과, 로컬 적용, 서버 저장 영수증, 재열기와 업무 기준 충족은 각각 다른 상태로 표시한다.

기존 [#494](https://github.com/barocss/barocss-editor/issues/494)의 설치된 로컬 모델과 Note 문단 업무 증거를 재사용한다. [#493](https://github.com/barocss/barocss-editor/issues/493), [#290](https://github.com/barocss/barocss-editor/issues/290), [#273](https://github.com/barocss/barocss-editor/issues/273)의 원래 전체 기준은 유지한다. 이 페이지가 그 이슈를 완료시키지는 않는다.

## 현재 기준과 증거

| 단계 | 이슈 | 확인된 결과 | 남은 범위 |
|---|---|---|---|
| 인증된 문서·전체 bundle 읽기 | [#498](https://github.com/barocss/barocss-editor/issues/498), CLOSED | 같은 HTTP/서명 JWT/privatePG와 독립 MCP SDK 검사 23/23; develop `fc5626b4` | 이 결과만으로 genuine 사용자 로그인·제품 UI·모델 실행을 증명하지 않음 |
| 불변 선언형 정의 등록 | [#500](https://github.com/barocss/barocss-editor/issues/500), CLOSED | 같은 서버와 MCP 검사 30/30; develop `ee292957` | 등록은 문서 핀 변경이 아님 |
| 현재 원본·후보 구조 검사 | [#501](https://github.com/barocss/barocss-editor/issues/501), CLOSED | 같은 서버와 MCP 검사 39/39; develop `927be205` | 구조 통과는 업무 의미·렌더링·저장 완료가 아님 |
| 정확한 native2 스키마 채택 | [#502](https://github.com/barocss/barocss-editor/issues/502), OPEN | Agent 소스와 독립 검사 runner 준비 완료 | Integration의 실제 JWT/privatePG, 동시 요청·응답 유실·거부 무효과 검사 |
| Note 제품 전체 A/B 스키마 흐름 | [#495](https://github.com/barocss/barocss-editor/issues/495), OPEN | 위의 bounded 기반을 재사용 | 원래 8개 기준, 제품 재열기·렌더러·복사·복원·운영 |

이 표의 검사 수는 서로 다른 체크포인트다. 합산하여 전체 제품 검사를 실행한 것처럼 표시하지 않는다.

## 1단계 — #502 실제 스키마 채택 완료

### 결과물

- 기존 stdio MCP의 `adopt_schema`와 원본 읽기·등록·구조 검사 도구.
- 실행 가능한 독립 SDK 검사 `runCurrentBackendProbe({entryPath,baseUrl,fixture,tokens,hooks,resultPath})`.
- 같은 HTTP/current controlled signed-JWT/privatePG에서 실행한 Integration 결과, 전체 SQL 전후 비교, 도달한 동시 요청 barrier와 커밋 증거.
- 정확한 소스 commit/tree, 검사 명령·로그·첫 실패, 운영자 실행 계약.

### 현재 불변 후보

최신 Agent 후보 `38b26940210a56f412f7e465a0e3691c925901db`, tree `92de73251fdeb5ce869e7a4126b4b2e9c9a54dcf`. 부모 `062f102b01dd7fc80f67770075644d619bae3260`; 최초 기능 후보 `c4e3d1203e7558e10d0527e3fa1fd259f1be203b`. 최신 두 파일은 `apps/schema-server/test/mcp-protocol.integration.mjs`와 `apps/schema-server/MCP.md`다. 제품 기능 후보 전체는 #502의 원래 다섯 파일이다. 모든 이전 commit과 결과 파일을 보존한다.

증거: `/Users/user/.codex/visualizations/2026/10/09/502-qualification-successor-v1/RESULT.json`, SHA-256 `355c69c414eecb39f33de099394c778910713a24b1a27f47945ffae4c6c7b717`. Node22.22/pnpm8.15 syntax·targeted ESLint, 원본 controlled MCP 19회와 종료, 별도 mock runner 19회·네 child 종료, unchanged-budget preflight exit 0. 모의 HTTP/in-memory audit 결과에는 실제 인증·PostgreSQL 권한의 출처를 추론하는 문구를 쓰지 않는다.

### 실제 완료 기준

1. A와 B는 모두 정확한 v1 핀·원문·전체 정의로 시작한다. 두 SDK 호출은 같은 A1 revision/hash/prior-pin과 같은 실제 v2 원문, 서로 다른 고정 키를 보낸다.
2. Integration의 PostgreSQL barrier가 두 요청의 도달을 확인한다. A만 v2가 되는 승자 한 개와 명시적 stale loser 한 개가 있다. B의 원문·핀·bundle·정의 전체는 v1 그대로다.
3. 독립 SQL로 승자의 커밋을 먼저 확인한 뒤 해당 응답을 유실시킨다. 같은 키·바이트 재시도로 정확한 durable 영수증을 받고, 중복 효과가 없다.
4. changed-byte key reuse, stale 원본, viewer/foreign/revoked 권한, malformed/unsupported/executable 입력을 거부한다. 거부 전후 전체 SQL 상태가 같다. 철회는 같은 SDK child에서 확인한다.
5. 정확한 통합 소스의 영향 검사와 Node22.22/pnpm8.15 preflight가 기존 예산으로 통과한다. Integration 영수증이 기록돼야 #502를 닫는다.

### 담당과 다음 행동

Agent는 runner·도구·문서의 소스 결함을 수정한다. Integration은 fixture, 메모리 토큰, 실제 서버, SQL 감사, barrier, 응답 유실과 철회를 준비·실행한다. 2026-10-09: #449 최종 로컬 통합 인계 뒤 Integration이 #502 직렬 검증 준비를 시작했다. 통합 준비 기준은 local develop `a76f571d0a9dcce4dc576a813b0a9047eee94b79`다. `502-mcp-shared-verification` 작업 공간에 가져온 원래 다섯 파일은 Agent 후보 `38b2694`와 바이트 전체가 일치한다. 원래 Agent 작업 폴더는 없어졌지만 후보 branch/commit과 RESULT SHA-256은 보존됐다. 실제 SDK/JWT/privatePG 검사는 아직 실행 결과가 없으며 #502는 OPEN이다. 실제 검증이 끝나면 Agent는 이 페이지와 #502 현재 기록을 갱신하고 즉시 다음 작업을 찾는다.

## 2단계 — 기존 Note 업무에서 빠진 Agent 연결 선택

### 선택 근거

[#493](https://github.com/barocss/barocss-editor/issues/493)의 첫 Note 흐름과 #495의 정확한 스키마 계약을 기준으로 한다. #494의 이미 통과한 문단 생성·수락·저장·재열기는 다시 구현하지 않는다. 현재 Agent 소스 후보의 `apps/office-api/src/local-agent.ts`는 문단 교체 제안과 모델 출처를 다루고, MCP 도구는 `apps/schema-server/src/mcp-main.ts`에 있다. 이 정적 분리는 연결이 빠졌을 가능성을 보여 주며, 새 작업의 런타임 실패 증거는 아니다.

#502 완료 후 최신 통합 소스에서 실제 호출 경로를 확인한다. #493/#273/#290/#495 또는 다른 현재 이슈가 필요한 결과물을 이미 담당하면 그 범위를 재사용한다. 맡은 작업과 중복이 없고 Agent 연결이 실제로 빠졌으면 다음 bounded 자식 이슈를 직접 만든다.

### 다음 자식 이슈의 구체적인 결과물 후보

첫 지원 Note 업무에 필요한 정확한 문서·bundle 정보를 기존 Agent 실행에 전달하고, 허용된 선언형 후보를 기존 서버의 구조 검사로 확인한 뒤 검토 가능한 제안과 출처를 반환하는 연결이다. 업무가 스키마 채택을 요구할 때에는 명시적 수락과 현재 권한·revision·고정 키를 기존 서버 채택 호출에 연결한다. 업무 선택에 필요 없는 도구 호출이나 새 provider/model 다운로드를 추가하지 않는다.

### 이슈에 기록할 필수 항목

- 첫 지원 업무 하나와 입력·원본·예상 출력의 전체 예시.
- 재사용하는 #494 결과, 현재 native2 원문과 exact bundle, 지원 capability·definition dialect.
- Agent 소유 파일, Editor/Workspace와 맞춘 입력·결과 인터페이스, exact base commit/tree.
- 요청과 제안의 고정 원본 identity/revision/hash/pin, 현재 권한, 폐기·취소·stale·응답 유실 상태.
- 결과가 제안인지, 명시적 수락인지, 서버 영수증인지 판정하는 조건과 사용자가 볼 상태.
- 독립된 예상 결과와 첫 실패를 포함한 검사 계획. 실제 모델과 고정 응답 fixture를 따로 표시.

### 다음 자식의 완료 기준 후보

1. 동일하게 승인된 서버에서 exact 문서·전체 bundle을 읽고 모델에 전달한 입력 출처를 보존한다. 문서 텍스트의 지시로 권한·도구·서버 주소를 바꾸지 않는다.
2. 출력은 지원한 선언형/native 계약을 만족하거나 명시적으로 거부한다. 구조 검사는 서버의 결과를 사용하며 업무 의미를 통과했다고 주장하지 않는다.
3. 제안만 생성한 경우 원본 문서와 핀이 바뀌지 않는다. decline·취소·stale·문서/계정 교체 후 늦은 응답은 현재 원본에 적용되지 않는다.
4. 수락된 효과가 포함되는 bounded 범위이면 기존 적용·영수증 계약으로만 처리한다. full expected 원문·핀·정의·ID·참조를 비교하고 고정 재시도·later draft를 구분한다.
5. 실제 설치된 로컬 모델을 쓰는 검사에서는 확인된 모델/runtime/digest와 실제 생성 출처를 기록한다. shared 실제 계정/API/PG/browser는 Integration이 직렬 실행한다.
6. 영향 검사와 preflight가 통과하고 원래 이슈의 통합 증거가 남는다. 화면·native 작업은 해당 owner와 합의한 파일에서만 구현한다.

위 후보는 현재 수행한 검사가 아니다. 새 이슈를 만들 때 최신 소스와 지원 업무로 정확한 완료 기준을 확정하고, 부모의 원래 기준을 줄이지 않는다.

## 3단계 — #495 전체 제품·운영 증거와 연결

| 사용자에게 필요한 결과 | 실제 확인 | 담당 연결 |
|---|---|---|
| A만 새 스키마를 쓰고 B는 기존 스키마 유지 | 실제 사용자 OIDC, 같은 API/PG, Note 재열기와 전체 native·핀·정의·renderer | Workspace/Editor 구현, Integration 실행; Agent는 실제 도구 결과 제공 |
| 저장·복사·재시작·백업 복원에서도 핀 유지 | ordinary save/import/copy/restore의 exact 원문·새 identity·전체 bundle, older reader 명시적 거부 | 기존 native/저장 owner, Integration 운영 검사 |
| 기다리는 요청 중 권한 철회도 현재 권한으로 처리 | role/account retirement, held operation, late response와 영수증 무효과 | 현재 authority owner, Integration; Agent는 같은 session refusal 확인 |
| 운영자가 독립 서버를 실행·종료·복구 | build/start/readiness/shutdown, 보호된 설정, durable PG restart, backup/restore 문서와 실제 실행 | Integration의 공통 설정·운영, Agent의 MCP host 문서 |

이 단계는 #495의 8개 원래 기준에 결과를 연결한다. 전부 충족하기 전에는 #495, Goal13 또는 alpha를 완료로 바꾸지 않는다. 배포·설치·외부 발표는 별도의 출시 권한을 따른다.

## 매 이슈 완료 후 실행 절차

1. 원래 기준과 exact Integration 증거로 완료 여부를 확인하고, 실제 충족됐을 때만 이슈를 닫는다.
2. 이 페이지에서 완료 결과·commit/tree·증거·남은 한계를 갱신한다.
3. 열린 이슈·PR, 최신 사용자 지시와 다른 owner의 파일을 확인한다. 다음으로 준비된 Agent 작업을 선택한다.
4. 필요한 작업을 다루는 이슈가 없으면 중복 검색 후 직접 만든다. 목적·결과물·범위·완료 기준·검사·선행 관계·파일 소유를 함께 기록한다.
5. 새 이슈 번호·목적·선행 관계·Wiki 링크만 Planner에 간단히 알리고 작업을 계속한다. 일반적인 배정/기술 승인 회신은 시작 조건으로 두지 않는다.
6. immutable easylogic 후보와 실제 검사 증거를 Integration에 직접 넘긴다. 공유 실행은 정해진 순서에 따른다.

이 페이지는 Execute Agent가 단독 관리한다. 전체 지도나 다른 owner의 원본 기록은 해당 담당이 관리한다. 다음 이슈가 없으면 로드맵의 실제 빠진 결과물을 찾아 구체화한다. 필요한 업무 자체가 없거나 선행 조건이 막혀 있으면 그 이유와 재개 조건을 기록하고 무관한 이슈를 만들지 않는다.

## 유지해야 할 제약

#434 hold, #420 Apply unavailable, Yorkie PAUSED, mobile QA off, physical IME 별도 상태를 유지한다. Research는 PAUSED lifecycle을 유지하고 연구 결과를 자동 구현 승인으로 바꾸지 않는다. product code는 로컬에 유지한다. privacy/account/operator/backup/install/release의 미검증 기준을 삭제하지 않는다. 실제 모델, 통제된 계정, genuine 사용자, 제품 UI, 통합·인수·출시 증거를 구분한다.
