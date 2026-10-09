# Execute Workspace 로드맵

담당: Execute Workspace. 갱신 기준: 2026-10-09 사용자 직접 지시. 원래 제품 목표는 [저장소 로드맵](https://github.com/barocss/barocss-editor/blob/main/docs/ROADMAP.md), [제품 전달 지도](Product-Delivery-Map), [#495](https://github.com/barocss/barocss-editor/issues/495)와 [#290](https://github.com/barocss/barocss-editor/issues/290)의 완료 기준을 따른다. 원격 main 문서는 목표와 역사 자료다. 구현 상태는 아래 고정 로컬 commit과 실행 증거를 기준으로 판단한다.

## 사용자가 얻어야 할 결과

사람이 Office에서 현재 권한으로 원본을 열고, 정확한 스키마 버전을 확인하며, 변경 후보를 검증한 뒤 명시적으로 채택할 수 있어야 한다. A가 v2를 선택해도 B는 v1을 유지해야 한다. 저장·재열기·재시작·사본·백업에서 본문, 안정 ID와 선택한 정의가 보존돼야 한다. 권한이 끝나거나 원본이 바뀌면 오래된 작업은 중단해야 한다.

Project에서는 저장된 원본의 의견과 수정 요청을 정확한 원본 버전에 연결한다. 원본·AI 제안·사용자가 확정한 기준·실제 검사 결과를 구분한다. 검사 코드를 만든 사실과 실제 업무 흐름을 통과한 사실을 구분한다.

## 진행 원칙

1. 담당 작업의 구현·관련 검사·전체 preflight·로컬 commit·직접 Integration 인계를 마치면 다음 작업을 찾는다. 전체 이슈의 인수 조건은 실제 통합 증거가 충족될 때만 완료 처리한다.
2. 기존 이슈의 목적, 최신 댓글, 담당자와 선행 조건을 먼저 확인한다. 맞는 기존 이슈를 재사용한다. 필요한 결과를 맡는 이슈가 없을 때만 중복 확인 후 새 이슈를 만든다.
3. 다음 이슈에 목적, 범위, 완료 기준, 정확한 기준 commit, 파일 소유권, 인터페이스, 선행 조건, 검사와 복구 지점을 기록한 후 격리 브랜치에서 구현한다. 단순히 OPEN이라는 이유로 보류 작업을 활성화하지 않는다.
4. Workspace는 이 페이지와 담당 이슈를 직접 관리한다. Planner에는 새로 만든 이슈와 담당 범위만 알린다. Editor/Agent와 인터페이스를 직접 합의하고, 완료 후보와 실제 검사 근거를 Integration에 직접 전달한다.
5. Integration은 local develop, 공유 설정·package·lock·정책, 브라우저·API·private PostgreSQL을 직렬로 소유한다. 각 소유자의 진행 중인 파일과 원자 작업을 보호한다. 제품 코드는 로컬에 유지한다.
6. `.nvmrc` Node 22.22.0, pnpm 8.15.0과 검사 허용치는 바꾸지 않는다. 원본 실패와 수정 실패를 보존한다. 통제된 계정/응답과 실제 로그인/서버/DB 결과를 구분한다.

## 현재 상태와 우선순위

| 순서 | 결과물·이슈 | Workspace 현재 상태 | 남은 조건·다음 행동 |
| --- | --- | --- | --- |
| 1 | #497 읽기 수명 종료 시 별도 native2 화면 닫기 | Workspace 후보 `4f153865`와 정확한 소스 검사 완료, Editor/Integration 인계. 이전 후보 `660829ad`와 통합 `383ac5ac` 보존 | Editor 네 파일 소비/preflight → 통합 → Integration 화면·만료·계정 전환 검사 |
| 2 | [#503](https://github.com/barocss/barocss-editor/issues/503) 현재 Office 로그인으로 정확한 native2 검증·채택 요청 전달 | 등록·담당 확정. 기존 Office 경로는 GET만 허용. 서비스의 validation POST와 snapshot PUT은 이미 있음. #503으로 정확한 브라우저 전달 경계 소유 확정 | 격리된 #503 구현에서 원본 raw/CAS/pin/key 보존, 응답 검증과 잃은 ACK 복구 구현. 실제 같은 DB 검사는 Integration |
| 3 | #495 사용자 A만 스키마 v2를 채택하고 B는 v1 유지 | #498 읽기, #500 등록, #501 검증의 제한된 통합 결과 있음. #502 MCP 채택 후보는 Agent 소유 | 위 전달 계층과 Editor의 정확한 native 소비 경계를 연결. 같은 원본 revision 경쟁, B 전체 불변, 재열기·재시작 증거 필요 |
| 4 | #495 일반 발견·편집·사본·백업의 native2 보존 | 전체 완료 아님. 지원되는 기존 codec/store와 보호된 편집 대상 재사용 | 정확한 현재 소스에서 손실/거부를 재현한 작업만 다음 이슈로 선택. catalog/UI를 근거 없이 활성화하지 않음 |
| 5 | #290 저장된 Word 의견을 현재 Project 원본 pin에 연결 | Workspace `773cc2aa`의 네 파일 후보와 검사 완료, Integration 인계됨 | Editor producer와 실제 UI/API/DB 조립, 과거 의견·새 pin·잃은 ACK·권한 회수 검사 |
| 6 | 운영·개인정보·설치·복원과 전체 인수 | #414/#419/#322 등 기존 이슈와 보류 조건 유지 | 자산·복원 선행과 독립 대상이 준비된 후 해당 소유 범위만 구현. 제품 본문/권한/원본의 전체 인수와 출시 판단은 별도 |

## 단계 1 — 현재 읽기 화면의 수명 종료

**완성 모습:** private clearSession, 로그인 교체, 토큰 만료 또는 호스트 종료가 발생하면 별도 읽기 화면이 닫힌다. 현재 원본의 모델, 마지막/중첩 입력, selection, history와 저장 상태는 유지된다. 화면 render나 polling에 의존하지 않는다.

**정확한 경계:** factory와 read result가 `subscribeRetirement(callback): unsubscribe`를 제공한다. terminal이며 이미 종료된 구독은 동기로 알린다. 결과만 닫아도 factory는 유지된다. 후속 read는 이전 결과만 종료한다. 만료 deadline timer와 구독을 종료 시 제거한다. 이미 처리 중인 늦은 응답은 반환하지 않는다.

**파일 소유:** Workspace `apps/office/src/auth-client.ts`, `native2-authenticated-reader.ts`, `main.tsx`, `native2-authenticated-reader.test.ts`. Editor는 기존 네 #497 Note 파일. Integration은 공동 화면/실제 인증/DB 검사만 직렬 실행한다.

**검사:** 원래 소스에서 종료 알림 없는 RED; 로그아웃/로그인 교체/정확한 deadline/clock jump/구독 해제/후속 read/늦은 body 거부; 기존 auth·native·Note 회귀; Node/pnpm 전체 preflight. 실제 Office/Note 화면에서 stage만 닫히는 증거를 얻기 전 전체 #497을 닫지 않는다. 미관측 서버 membership ABA는 로컬 timer로 증명하지 않는다.

## 단계 2 — 브라우저의 정확한 검증·채택 전달

**필요한 이유:** 전용 schema-server의 validation와 snapshot CAS API 및 Agent MCP 경로는 존재한다. Office의 GET 전용 proxy/reader로는 사용자의 명시적 검증·채택 요청과 receipt 회수를 전달할 수 없다. 별도 구현 이슈가 없으면 parent #495의 이 좁은 결손을 맡는 child를 만든다.

**완성 모습:** 현재 Office memory login과 명시한 문서 scope로만 검증·채택을 요청한다. 후보의 원본 UTF-8 문자열, source revision/hash/prior pin과 idempotency key를 그대로 고정한다. 검증 성공을 저장 완료로 표시하지 않는다. 저장 완료는 정확한 service receipt를 검증한 뒤에만 전달한다. 잃은 ACK에는 기존 receipt 조회와 같은 key/bytes로 복구한다.

**범위:** 새 Office private mutation client와 검사, 기존 순수 proxy 정책/검사, Office 사용 설명. 공유 Vite 설정과 실제 listener/DB/browser는 Integration. Note 원본 편집이나 UI 버튼은 Editor의 합의한 후속 범위다. 새로운 store, 권한 출처, schema 실행기나 자동 재시도/재기준화는 만들지 않는다.

**완료 검사:** 기본 GET 모드는 쓰기를 계속 거부; 명시 활성화에서 정확한 validation POST/snapshot PUT/receipt GET만 허용; 외부 origin·redirect·URL/token/role 주입·잘못된 key/형식·과대 응답·바뀐 scope·만료·late response 거부; 원본 string/배열 순서/pin/CAS/key 보존; 잘못된/외국 문서/거짓 revision/raw/hash receipt 거부; 고정 lost-ACK 복구; 단위·network·전체 preflight와 통합 같은 DB 증거.

## 단계 3 — 하나의 실제 A/B 사용자 흐름

**사용 순서:** A와 B가 서로 독립된 v1 문서를 연다 → A가 저장된 정확한 v2 정의를 선택한다 → 후보를 구조 검증한다 → A가 명시적으로 채택한다 → A를 다시 열면 v2, B를 다시 열면 v1이다. 서식·본문·안정 ID·모든 선택 pin/전이 정의가 각각 보존된다.

**실패 순서:** 같은 A1 revision에서 두 채택 요청이 겹치면 한 효과만 발생한다. 오래된 원본/pin, 현재 권한 부족, unsupported renderer/kind, 누락 정의와 malformed 후보는 이름 있는 오류로 거부한다. commit 뒤 응답을 잃어도 같은 key의 고정 요청은 하나의 기존 receipt로 복구한다. 실제 DB/API/browser 재시작 이후 같은 결과를 다시 읽는다.

**인수 조건:** #495의 원래 여덟 기준과 #497/#502의 원래 기준을 별도로 대조한다. 하나의 source 테스트나 controlled transport 통과를 실제 로그인·LLM·사용자 화면·전체 운영 완료로 바꾸지 않는다. Integration은 source/compiled/source hash/명령/종료 코드/DB 전후/실제 화면을 함께 고정한다.

## 단계 4 — 일반 파일과 Project 흐름

Native2의 일반 catalog, edit/save, 사본과 backup/restore는 단계 3 뒤에 원본 보존 여부를 확인하며 연결한다. 사본은 새 문서 ID와 기존 정확한 정의를 보존한다. 복구/업무 항목의 신뢰 ID는 새 사본에 자동 상속하지 않는다. 별도 데이터베이스나 새 문서 모델을 만들지 않는다.

#290에서는 이미 저장된 고유 Word 의견을 선택하고, 현재 원본 pin으로 의견 또는 수정 요청을 저장한다. 같은 thread의 오래된 Project 의견은 과거 pin에 남는다. 중복과 lost ACK에는 원래 고정 작업의 raw/revision을 비교한다. Word 원본에 댓글을 다시 삽입하지 않는다. 실제 사람이 찾고 검토하고 저장·재열기할 수 있는 전체 흐름을 통합 근거로 확인한다.

## 작업별 종료 기록

각 작업은 기준 commit/tree, 브랜치, 정확한 파일 목록, 첫 실패, 최종 후보 SHA/tree, 검사 command/exit/hash, native/authority/recovery 결과, Integration 인계, 미검증 항목과 다음 이슈를 남긴다. 구현 → 검사 → 로컬 통합 → 원래 완료 기준 인수 → 출시는 서로 다른 상태다. 원자 작업이 끝나기 전에 소유자를 바꾸거나 후보를 삭제하지 않는다.

## 유지할 보류와 제한

#434 사용자 보류, #420 Apply unavailable, Yorkie paused, 모바일 QA 중지, 물리 OS IME 별도, Research PAUSED를 유지한다. 개인정보·계정·운영자·backup·설치·전체 Goal13·출시 기준은 미완료다. #494의 이미 인수한 근거는 재사용한다. 새로운 사용자 승인 없이 제품 코드 push/PR/배포/출시는 실행하지 않는다.

## 최신 고정 후보 — #497

Workspace commit `4f153865942ed3150193212f000ab0e5d2d1ccdc`, tree `01b7e247472b3bfac8fff65c421586bf08848a11`, parent accepted `927be2053c1d9ee5d2fa5fa84b3e824feed5fff0`. 네 Office 파일만 변경한 clean `codex/497-read-retirement-workspace`이다. 처음 네 종료 알림 검사는 실패했고 기존 여섯 검사는 통과했다. 최종 focused 13/13, 정확한 후보의 auth/native/Note 10 files 149/149, 전체 Node22.22.0/pnpm8.15.0 preflight exit 0과 unchanged budget을 기록했다. lint 새 오류 0, source 45 projects/known 3, Office/Note test types 0/0. 첫 구현 치환 오류, fake timer 검사 오류, lint/type 수정도 삭제하지 않았다.

고정 로컬 RESULT SHA-256 `9103867437d6fee9142030e52abb7c47eb7cce11f4fef15d2b388051e36b2eb5`. 경로 `/Users/user/.codex/visualizations/2026/10/09/497-workspace-read-retirement-v1/RESULT.json`. Editor와 Integration에 직접 전달했다. 새 Editor 소비 후보와 통합 화면/만료/계정 전환은 별도이며 #497은 OPEN이다.

## 다음 실행 — #503

[#503](https://github.com/barocss/barocss-editor/issues/503)을 기존 모든 이슈와 native2 전달 검색으로 중복 확인 후 만들었다. Parent #495의 전체 결과를 바꾸지 않고, 아직 없는 Office 브라우저의 정확한 검증·채택/receipt 경계를 맡는다. 기존 #501은 서버/MCP 검증, #502는 Agent MCP 채택이므로 이 경계와 다르다. Workspace 소유 다섯 파일은 새 `native2-authenticated-mutation.ts`/검사, 기존 `native2-proxy-policy.ts`/검사, Office README다. 기준은 accepted927과 별도 고정497 producer4f153865이며, 생산자/통합 상태를 구분한다. 기존 원본 거부 재현부터 시작한다. Planner에는 생성 이슈와 범위만 알렸다.
