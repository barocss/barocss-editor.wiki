# 검증 실행 로드맵

관리자: Execute Verification. 갱신: 2026-10-09 KST.

## 실행 규칙

사용자의 2026-10-09 지시에 따라 Execute가 다음 작업을 직접 고르고 진행한다.

1. 현재 이슈의 원래 완료 기준과 필요한 검사를 충족한다. 실제 통합 결과를 확인한 뒤 완료 처리한다.
2. 완료 즉시 열린 이슈·PR·관련 댓글과 이 로드맵을 확인한다. 선행 조건이 충족된 기존 이슈를 먼저 고른다.
3. 필요한 다음 작업을 맡은 이슈가 없으면 중복을 확인한다. 목적·범위·완료 기준·검증 방법·선행 관계를 가진 이슈를 만든다.
4. 선택한 이슈와 진행 상태를 이 위키에 기록하고 구현·검증을 계속한다. 매번 Planner의 작업 선택을 기다리지 않는다.
5. 새 이슈를 만들면 Planner에게 이슈 번호·목적·링크만 짧게 알린다. 상세 상태와 증거는 이슈와 위키에 기록한다.

이 채팅의 연속 진행 점검을 10분 간격으로 등록했다. 현재 실행은 계속하며, 다음 점검에서도 이 위키와 실제 이슈·로컬 소스를 확인한다. 같은 상태의 반복 알림은 보내지 않는다.

현재 담당자와 파일 소유권을 확인한다. 공유 API/DB/브라우저 실행과 순차 develop 통합은 기존 Integration 담당자와 직접 연결한다. 사용자가 보류한 작업은 다음 작업으로 선택하지 않는다.

## 현재와 다음 작업

| 순서 | 이슈 | 상태와 필요한 결과 |
| --- | --- | --- |
| 완료 | [#449 실제 Word 결과 검증](https://github.com/barocss/barocss-editor/issues/449) | local develop a76f571d/tree ed056479의 원래 7개 기준을 Execute Verification이 대조하고 CLOSED로 재조회했다. 실제 v16/v9 증거, controlled17, mixed client 수정, button7/3 Chromium과 최종35-path gate/통합 회귀를 수락했다. final-tree genuine/mixed UI 재실행으로 표시하지 않는다. |
| 완료 | [#423 native requirement–decision pair](https://github.com/barocss/barocss-editor/issues/423) | clean develop d33f06c5/tree33b1의 원래 7개 기준을 수락하고 CLOSED 재조회했다. 실제 auth1/local3, focused107, runtime 진단1, 필수 preflight0와 정확한 소스·compiled·증거 해시를 확인했다. 최초 실패와 한 파일 기대값 수정은 별도 이력으로 보존했다. |
| 현재 | [#428 정확한 criterion 확인](https://github.com/barocss/barocss-editor/issues/428) | #423 완료 후 시작했다. 실제 trusted-original→local backup/restored/new-ID derived 문서의 confirmation/UI 무상속과 preview/native 회귀를 준비한다. 기존 구현을 재사용하고 원래 6개 기준을 유지한다. |
| 다음 | [#431 실제 등록 검증 실행](https://github.com/barocss/barocss-editor/issues/431) | #423/#428 기준 완료 뒤 기존 실제 버튼 검증 증거와 actual restored-new-ID confirmation/execution/UI 무상속 기준을 대조한다. |
| 이후 | [#493 Note 업무 흐름](https://github.com/barocss/barocss-editor/issues/493), [#290 연결 업무](https://github.com/barocss/barocss-editor/issues/290) | 현재 구현 상태를 확인하고 실제 업무 결과 검증을 맡은 기존 이슈를 우선한다. 빠진 최소 범위에만 새 이슈를 만든다. |

다음 후보는 실행 시작 때 다시 확인한다. 다른 담당자가 이미 처리한 결과와 새 사용자 지시를 반영한다. 보류된 Yorkie와 #434, 별도 출시 인수 기준은 현재 후보로 추가하지 않는다.

## #449 완료 증거와 남은 제품 한계

최종 #449 수락 — 2026-10-09: clean local develop a76f571d/tree ed056479. 원래7 기준 PASS, Issue CLOSED. Integration source35와 selected22 artifacts는 Git/worktree/frozen manifest 모두 일치했고 compiled77도 기존 실제 실행과 같았다. native decoder 본문은 추출 전후 같다. 최종 preflight53988 Node22.22.0/pnpm8.15.0 exit0/기존 budget 유지. integrated Word19/API3/producer66/semantic42/core35, compiled17 및 registered button7/3 actual Chromium이 통과했다. 처음 통합 batch의 environment19+stale build3 실패는 source 변경 없이 보정하고 원래 로그를 남겼다.

이 수락은 원래 #449 범위다. 전체 Goal/alpha/출시와 실제 derived confirmation/legacy execution UI인 #428/#431은 남는다. 기존 v16/v9를 final-tree browser replay로 바꾸지 않는다.

### 보존한 수락 전 이력

- 실제 브라우저: 보존 v16의 전체 사례가 통과했다. `x+24` 수식 초안 중 검사 거부, 계정 전환 뒤 늦은 응답 처리, 동일 DB 재시작, native/history/reference 보존과 cleanup을 확인했다.
- 실제 변경 v9: 적용된 보호 문단 변경은 failed 영수증을 만들었다. 같은 실행의 보존 사례 실패는 원래 기록에 남긴다.
- controlled API/전용 PostgreSQL/JWKS: 복사·복원 포함 17개 검사가 통과했다. 원본과 같은 bytes/hash/revision/business metadata의 복사 문서도 원본 결과를 상속하지 않았다. revision 4로 복원한 내용은 revision 2 영수증을 최신 증거로 바꾸지 않았다.
- gate: Node 22.22.0/pnpm 8.15.0. v16 preflight exit 0과 source32 일치 확인. 후속 copy/restore gate exit 0과 current source32 일치는 독립 qualification에서 확인했다.
- 당시 최신 회귀: shared verification list의 button/native 혼합 영수증을 기존 button-only decoder가 거부했다. 이후 정확한 3개 client/strict decoder 파일 수정과 회귀를 완료했다. 최종 수락은 위 기록을 따른다.
- 별도 기존 button executor 회귀: session39823 exit0, 7 checks/3 actual Chromium invocations. compiled registered executor/private PostgreSQL 증거이며 genuine OIDC/UI는 아니다. 첫 migration catalog assertion 실패를 보존하고 exact catalog 1줄을 수정했다. 추가된 service harness를 포함한 source33 및 이후 client 수정에는 새 gate가 필요하다.
- 당시 남은 항목: 수정 후 검사·최종 통합·회귀·원래 7개 기준 대조. 이후 모두 완료해 #449를 닫았다.

실제 브라우저·모델 증거와 controlled API/DB 증거의 범위를 구분한다. Chrome 155 close 실패와 physical OS IME 미실행은 별도 한계로 유지한다. 개별 조건 통과를 전체 제품·출시 완료로 바꾸지 않는다.

## 단계별 결과물과 완료 판단

### 단계 1 — #449 실제 Word 업무 결과의 독립 검증

사용자는 적용된 업무 결과 하나를 선택한다. 확인한 조건과 그 조건의 고정 참조를 보고 검사를 실행한다. 원문과 AI 제안, 사람의 수락, 저장된 적용 결과, 검증 결과를 각각 확인할 수 있어야 한다.

| 결과물 | 완료 판단 | 필요한 증거 |
| --- | --- | --- |
| 등록된 native 보존 evaluator와 신뢰된 attempt/output 연결 | 보호 native 문단이 같으면 passed, 다르면 failed. 누락·모호함·다른 업무 결과·미지원 조건은 통과할 수 없다. | 독립 작성한 비교 입력, 원래 전체 native 원본, 실제 적용 attempt, 저장된 output revision/hash, 서버 영수증. |
| 기존 Word 결과/조건 화면의 deliberate check | not run에서 사용자의 실행으로 진행한다. 실행 상태·결과·과거 상태·거부 이유와 다음 행동을 구분한다. | 실제 두 계정 UI 작성/확인/적용/검사/재열기. 원문과 pinned reference를 확인할 수 있는 화면. |
| 읽기와 재시도의 안전한 계약 | 검사 때문에 문서·모델·선택·history·저장 결과가 바뀌지 않는다. 응답 손실은 같은 요청으로 회복한다. | before/during/after full native/model/history/reference, DB before/after, 실제 응답 손실과 고정 retry, 동일 DB 재시작. |
| 복사·복원·계정 전환 경계 | 복사 문서가 원본 결과를 상속하지 않는다. 복원 후 과거 receipt를 최신 판정으로 바꾸지 않는다. 늦은 응답이 새 계정에 적용되지 않는다. | controlled copy/restore 17개와 실제 v16 late-account 검사. 각 증거의 범위를 그대로 표시한다. |
| 최종 통합 결과 | 이슈의 원래 7개 기준이 정확한 통합 소스에서 충족된다. | candidate/통합 HEAD 및 tree, 해시, 필수 preflight, 영향받은 회귀, terminal 결과, cleanup, 남은 한계. |

최종 mixed-receipt client 회귀와 영향 검사를 완료하고 #449 원래7 기준을 수락했다. 실제 prior v16/v9와 최종 compiled differential/strict decoder/통합 회귀를 조합한 범위다. #423을 다음 기존 이슈로 진행한다. 브라우저 SDK 145의 통과를 Chrome 155 호환성 통과로 바꾸지 않는다.

### 단계 2 — #423 업무 원본의 항목·버전·관계 보존

사용자는 requirement와 decision의 작성 내용을 보고 각 항목의 ID·버전과 명시된 방향의 고정 참조 관계를 확인한다. 문서 복사와 이동의 차이가 항목 정체성에 반영돼야 한다.

- 결과물: 기존 native payload/codec/domain/Word 화면과 원래 7개 기준에 대한 최종 수락 기록. 구현된 코드를 재사용한다.
- 확인할 동작: 저장·재열기·새 runtime에서 항목 ID와 버전 내용 유지, legacy 문서 유지, decision v2 작성 시 v1 reference 보존 및 재검토 표시.
- 거부 검사: malformed/중복 ID, unknown schema, missing/ambiguous locator, 관계 방향 오류, 없는 target version. 거부 후 full native bytes/storage 불변과 사용 가능한 설명을 확인한다.
- 실제 복사·복원: rich native 내용은 유지하고 독립 파생 항목에는 새 ID를 부여한다. 내부 관계를 새 ID로 remap하고 원본을 보존한다. 같은 항목의 move/view는 ID를 유지한다.
- 실제 권한·회복: OIDC/API/PostgreSQL/Word 저장·재열기, 동일 DB 재시작, viewer/revoked/cross-tenant 거부. 작성된 metadata가 신뢰된 승인이나 권한을 만들 수 없다.
- 종료: 원래 7개 기준을 현재 통합 소스에 대조하고 필요한 native/codec/domain/desktop 회귀와 preflight를 통과한다. 이슈 링크에 해시·terminal·화면·cleanup을 남긴다.

#### #423 현재 검사와 수정 순서 — 2026-10-09

| 순서 | 실행과 결과 | 다음 판단 |
| --- | --- | --- |
| 1 | a76f571d의 기존 실제 local 브라우저 3개 통과. rich 복사·새 ID 복원·이동·재열기, 잘못된 metadata 거부, legacy 보존을 확인했다. | 같은 소스의 증거로 보존한다. |
| 2 | 새 OIDC/API/전용 PostgreSQL의 auth 전체 1개 실패. native 작성·원래 Undo/Redo 뒤 일반 입력까지 도달했다. | 저장·재시작·권한 검사는 아직 도달하지 않았으므로 통과로 표시하지 않는다. |
| 3 | 독립 원인 확인: accepted #468은 원래 marks 생략을 유지한다. 옛 auth 검사는 그 자리에 marks=[]를 만들었다. | 기존 auth spec 1개만 수정한다. 원래 full native strict 비교·정확한 본문·Undo/Redo·버전·관계·권한 기준을 유지한다. |
| 4 | 기존 datastore 12개와 model 6개의 native insertion 검사를 실행하고 필수 preflight를 통과한다. | 정확한 후보 commit·차이·terminal 결과를 남긴 뒤 순차 통합한다. |
| 5 | clean develop d33에서 실제 auth 전체 사례 1개 통과. 원래 7개 기준의 증거·소스·cleanup 대조 완료. | #423 CLOSED. 다음 기존 이슈 #428 시작. |

수정 후보 d33f06c5/tree33b1af24의 한 파일 차이를 독립 확인했다. 기존 focused 107개와 필수 Node22.22.0/pnpm8.15.0 preflight42161이 통과했다. 별도 current session 진단 1개도 실제 작성 native 내용의 전체 export/항목/버전/관계를 다른 runtime SID에서 보존했다. 이 진단은 renderer를 stub 처리했으므로 브라우저·인증 증거로 표시하지 않는다. 이후 exact clean develop d33에서 원래 auth 전체 사례51146이 통과했다. OIDC/API/전용PG/작성·history/v2/v1pin/저장·재열기/같은DB 재시작/현재 권한·다른 회사 API와 directUI 거부 및 cleanup을 확인했다. source6의 Git/worktree, compiled77, selected17 artifacts를 독립 대조했다. #423 원래7을 수락해 CLOSED 재조회했다.

처음 실패한 실제 native 결과와 로그를 보존한다. 테스트가 실제 출력에서 기대값을 만들거나 marks 생략과 빈 배열을 같은 값으로 정규화하지 않는다. API·DB·브라우저 종료와 cleanup도 별도로 확인한다.

### 단계 3 — #428 사람이 확인한 정확한 조건의 기록

사용자는 화면에 표시된 criterion과 pinned decision을 명시적으로 확인한다. 기록은 서버가 부여한 actor/time과 정확한 확인 당시 내용에 연결돼야 한다.

- 결과물: 신뢰된 confirmation receipt와 현재 Word 화면의 정확한 내용 연결. 입력 source/proposal/confirmation/not-run verification을 구분한다.
- 원문 보존: 확인은 full native source와 입력·history를 바꾸지 않는다. 확인만으로 proposal 승인, paragraph Apply 또는 검증 passed를 만들지 않는다.
- 버전·회복: 현재 보이는 기준과 다른 최신/오래된 source, 변경·모호한 locator/reference, 오래된 account/root를 거부한다. 응답 손실·중복 클릭·같은 key 재시도는 같은 서버 기록을 유지한다. 다른 요청의 key 재사용은 거부한다.
- 복사·복원: trusted original에서 local restored/derived 새 문서로 이동하는 실제 경로를 확인한다. 원래 confirmation이 새 항목에 상속되면 안 된다. imported approved/actor/time과 ordinary save도 신뢰된 확인을 만들 수 없다.
- 권한·회복: writer/viewer/revoked/cross-tenant의 확인과 private lookup, 실제 저장·재열기·동일 DB 재시작을 확인한다.
- 종료: #423 선행 수락과 #420의 기존 preview/reject/stale 범위를 보존하고, 원래 6개 기준 및 후보/통합 검사를 완료한다. #420의 unavailable Apply를 이 작업으로 활성화하지 않는다.

#### #428 현재 작업과 검증 순서

1. **원래 기준 유지:** #428의 완료 기준 6개를 유지한다. 선행 #449/#423은 완료했다. 기존 confirmation 구현과 과거 증거를 현재 소스에 대조한다.
2. **검사 기대값 수정:** 기존 auth spec의 두 곳은 원래 없는 marks를 빈 배열로 만들었다. #468의 실제 계약에 맞춰 원래 생략을 유지한다. 기존 preview 검사의 옛 Undo 한계 assertion은 같은 원본 fixture의 전체 native 정확한 복원·반복 Undo/Redo·오래된 preview Apply 거부 검사로 바꾼다. 원래 실패 로그를 보존한다.
3. **실제 파생 경로 검증:** 신뢰된 확인 기록이 있는 원본에서 실제 로컬 backup/import 화면을 사용해 새 ID로 복원한다. 이후 명시적으로 서버 사본을 저장한다. rich native·고정 참조를 보존하고 business ID·문서 ID는 달라야 한다. 관계를 새 ID로 연결해야 한다. 원본 문서와 확인 기록은 그대로여야 한다.
4. **확인 기록 무상속:** 복원·사본 저장·재열기 뒤 UI는 미확인/검증 미실행을 표시해야 한다. private confirmation 목록은 비어 있어야 한다. 원본 확인 actor/time/receipt를 새 항목의 신뢰된 확인으로 표시하면 실패다.
5. **통합 검사:** 필요한 기존 domain/client/native/preview 검사와 필수 preflight를 실행한다. Integration이 실제 OIDC/API/전용PG 전체 auth를 순차 실행한다. 정확한 소스·terminal·실제 화면·정리를 기록한다.
6. **완료와 다음:** 원래 6개 기준을 충족한 뒤 #428을 완료 처리한다. 즉시 다음 기존 이슈 #431을 확인하고 시작한다. 현재 actual restore/confirmation 검사는 아직 실행 전이다.

현재 후보 e0d5f75a/tree9981e67은 accepted #502 이후 clean develop58ba를 기준으로 기존 검사 파일 2개만 바꿨다. preview6와 confirmation/domain/client/intent14가 통과했다. 고정 후보의 필수 preflight28673이 Node22.22.0/pnpm8.15.0에서 EXIT0으로 끝났다. 기존 budget을 유지했다. 정확한 Git/worktree 해시를 확인해 Integration에 전달했다. 실제 auth/restore와 privatePG7은 아직 실행 전이다. 별도로 현재 소스의 service10/API3 단위 검사13개가 EXIT0으로 통과했다. 역사적 예상 개수10을 실제 로그 개수13으로 바로잡았고 검사 기준은 바꾸지 않았다. 기존 original preview5 PASS/1 FAIL 기록은 보존했다. 현재 후보를 clean develop e0/tree9981로 통합했다. 실제 PG 첫 실행58560은 migration catalog 준비 단계에서 실패했다. 옛 expected0013/0014에 현재0015/0016이 빠져 있었다. 사용자·확인 기록·권한 검사는 아직 도달하지 않았다. Integration이 해당 목록만 보정하고 원래 PG7과 전체 auth/restore를 다시 실행한다. 처음 로그를 보존하며 이 실패를 제품 권한 오류나 PG7 통과로 표시하지 않는다. 이후 exact0015/0016 목록 한 줄을 보정해 현재 working-source privatePG7이 EXIT0으로 통과했다. 이전 checksum·idempotency와 원래 7개 assertion을 유지했다. 중복·불변 기록·RLS·문서 잠금·역할 ABA·권한 회수 결과를 독립 확인했다. controlled principal의 실제 DB 검사이며 OIDC/복원 UI 또는 최종 통합 통과로 바꾸지 않는다. 실제 두 주소의 auth/restore와 최종 source/gate는 남아 있다. 첫 실제 auth7677은 새 문서 가져오기 준비 화면에서 menu를 요구해 entry 단계 실패했다. native 작성·확인·복원은 아직 도달하지 않았다. 초기 화면은 native App/menu 이전에 기존 가져오기 컨트롤을 보인다. auth helper에 이 컨트롤 확인 2줄만 추가한 successor93ca4829/treec91287d4를 전달했다. 현재 문서의 메뉴 경로·전체 native/기록/권한/복원 oracle과 timeout은 유지했다. Office test types0/budget0와 전체 lint0/새 진단0으로 확인했다. 메뉴 label이나 header 이동을 원인으로 주장하지 않는다. 원래 실패·cleanup을 보존하고 전체 auth 재실행 후 최종 정확한 소스 gate를 수행한다.

실제 경로는 현재 확인된 v1 원본의 서버 재시작·재열기 직후부터 검사한다. 한 순차 실행에서 auth5191과 같은 소스의 local5186을 사용한다. 로컬 UI에서 Word 원본 가져오기 → 실제 전체 백업 다운로드 → 새 ID 복원 → 로컬 화면 미확인 → 복원 후 실제 백업 다운로드를 수행한다. 이 마지막 백업에서 native 파일 bytes를 그대로 추출해 인증 화면의 명시적 서버 사본 만들기에 전달한다. 두 주소 사이의 bytes 전달은 controlled 검사 설정이다. 로컬 제품에 개별 native JSON 내보내기 UI가 있다는 주장은 하지 않는다.

현재 server/store 관련 변경을 확인했다. 기존 confirmation store/migration/route/fixture는 유지되지만 document/membership 의존성이 바뀌었다. 기존 service/API 단위 검사의 실제 현재 개수는10+3=13이며 통과했다. 실제 privatePG integrity7의 현재 실행도 준비한다. 공유 runtime과 compile·PG·브라우저 실행은 Integration이 맡는다.

소유한 검사 파일은 기존 `apps/office/tests/criterion-confirmation-auth.spec.ts`, `apps/word/test/paragraph-proposal.test.ts`다. 제품 source 변경이 필요한지는 실패 근거로 판단한다. prepared plan이나 과거 실행 결과를 현재 실제 통과로 표시하지 않는다.

### 단계 4 — #431 실제 검사를 실행한 기록과 과거 판정

사용자는 등록된 fictional button 조건의 not run/running/passed/failed/unsupported/error/historical 상태를 구분한다. 실제 terminal 검사만 판정을 만들 수 있어야 한다.

- 결과물: 실제 browser specimen 실행 출력, 독립 수치 판정, 확인한 조건·참조·confirmation·specimen·evaluator의 정확한 연결과 서버 영수증.
- 결과 검사: 지원되는 실제 색을 읽어 기준을 독립 계산한다. 의도한 실패 specimen은 failed, 미지원 specimen은 unsupported가 된다. 통과를 위해 기준이나 assertion을 낮추지 않는다.
- 신뢰 경계: client success/actor/time/output, ordinary save, imported/copied/restored fields로 신뢰된 execution record를 만들 수 없다. requester와 executor를 구분한다.
- 과거·회복: criterion/reference/confirmation/specimen 변경, 응답 손실, 동시 duplicate, key conflict의 결과를 명시한다. 새 버전에 과거 passed를 상속하지 않는다.
- 권한·저장: current writer/viewer/revoked/cross-tenant request/private lookup, 실제 API/PG 및 같은 DB 재시작에서 정확한 output bytes/digests를 확인한다.
- 종료: #423/#428/#420 영향 검사, native editing/history/save/reopen 및 preflight를 정확한 candidate/통합 source에서 확인하고 원래 6개 기준을 마친다.

### 단계 5 — 완성된 Note 업무 흐름의 다음 검증

목표 결과는 [#493](https://github.com/barocss/barocss-editor/issues/493)의 request → proposal → review/decline → explicit apply → confirmed save → reopen이다. 부분 adapter, README, 단위 테스트만으로 이 흐름을 완료 처리하지 않는다.

1. 기존 [#290](https://github.com/barocss/barocss-editor/issues/290)의 durable work/result/source/pin 기록, Note native/history/저장 계약, 이미 확보한 모델 실행 증거를 확인한다.
2. 현재 [#495](https://github.com/barocss/barocss-editor/issues/495)/[#497](https://github.com/barocss/barocss-editor/issues/497)/[#502](https://github.com/barocss/barocss-editor/issues/502) 담당자의 실제 통합 상태를 확인한다. 같은 코드를 중복 구현하지 않는다.
3. 준비된 Note 전체 흐름에서 무엇이 아직 검증되지 않았는지 실제 source와 실행으로 좁힌다. 사람이 확인한 조건의 지원 범위, 적용 결과의 정확한 native identity/version, 신뢰된 저장과 다시 열기를 확인한다.
4. 기존 이슈가 해당 검증을 소유하면 그 이슈를 진행한다. 소유한 이슈가 없으면 최소 빠진 결과 하나를 위한 child issue를 만든다. 존재하지 않는 회사 조건을 만들어 passed로 처리하지 않는다.
5. 흐름 실패를 재현하고 고친 뒤 같은 조건으로 실행한다. 원본·제안·수락·적용·저장·검증의 차이와 실패 원인·복구 행동이 사용자에게 드러나야 한다.

## 완료 시 남겨야 할 결과물

| 결과물 | 기록 내용 |
| --- | --- |
| 사용자가 확인할 동작 | 구현된 화면 또는 실행 경로, 정상 결과와 명시된 거부/실패·회복 행동. |
| 구현 연결 | 재사용한 기존 API/component/store, 소유 파일, candidate SHA/tree와 실제 통합 SHA/tree. |
| 독립 검증 | 실행 명령과 terminal exit, 테스트 source hash, 전체 native 입력/기대값/결과 digest, 실제 관찰한 상태. |
| 권한과 회복 | 현재 authority, account/role 전환, stale 입력, 실제 응답 손실, 동일 요청 retry, 저장·재열기·재시작의 해당 증거. |
| 이력 | 원래 실패, 수정 후 결과, cleanup, 미실행 범위. 실패 기록을 통과 기록으로 덮지 않는다. |
| 다음 작업 | 해결한 기준, 남은 선행 관계, 다음 기존 이슈 또는 새 이슈의 번호·목적. |

이슈의 원래 완료 기준은 이 표보다 우선한다. 기존 부채나 실행 불가 사유를 통과로 바꾸지 않는다. 비밀정보와 private 원문을 공개 위키에 복사하지 않는다.

## 새 이슈를 만들 때 적을 내용

- 목적: 사용자가 완료할 업무와 현재 실제 막힌 동작.
- 재사용·중복 확인: 기존 이슈·PR·코드·검사와 빠진 책임 범위.
- 범위: 한 결과물의 source/API/native/UI 경로와 소유 파일. 선행 이슈·담당자·기준 commit.
- 완료 기준: 사용자가 확인할 결과, 정상·실패·거부·회복 행동, 보존할 원본과 신뢰 경계.
- 검사: 필요한 단위·native·실제 desktop/OIDC/API/PG 검사와 정확한 source 연결. 실제 실행과 controlled probe를 표시한다.
- 제외·한계: 별도 출시·mobile·physical IME 등 이 작업이 완료하지 않는 요구의 기존 위치.
- 다음 관계: 이 이슈가 완료되면 가능한 다음 사용자 동작과 후속 이슈.

새 이슈 생성 후 이 페이지에 순서를 기록하고, Planner에게 번호·목적·링크만 알린다. 실제 실행 가능한 작업은 이어서 진행한다.

## 관련 기록

- [#449 구현 계약](Execute-Verification-449)
- [제품 실행 지도](Product-Delivery-Map)
- [운영 역할과 통합 소유권](Wonffice-Operating-Model)
- [저장소 로드맵](https://github.com/barocss/barocss-editor/blob/main/docs/ROADMAP.md)

현재 이슈의 실제 상태와 증거는 이슈의 Current work record에 기록한다. 이 페이지는 작업 순서·선행 관계·다음 이슈 생성 판단을 관리한다. 완료된 이슈도 링크와 결과를 남긴다.
