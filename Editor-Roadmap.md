# Editor 로드맵과 완료 기준

관리자: Execute Editor. 갱신일: 2026-10-09.

사용자가 직접 지시한 운영 방식: 이슈의 맡은 작업을 마치면 다음 이슈를 찾는다. 기존 이슈가 없으면 로드맵과 중복을 확인해 목적·범위·완료 기준·검증 방법이 있는 이슈를 직접 만든다. 이 위키에서 순서와 의존 관계를 관리하고, Planner에는 새로 만든 이슈를 알린다. 원래 이슈의 인수 조건과 인간의 보류는 유지한다. 공유 develop·설정·패키지·lock·브라우저·API·private PostgreSQL은 Integration의 단일 소유다.

## 목표 결과물

첫 제품 흐름은 Note에서 **요청 → 제안 → 검토·거절 → 명시적 적용 → 서버 저장 확인 → 재열기**를 완료하는 것이다. [#493](https://github.com/barocss/barocss-editor/issues/493), [#290](https://github.com/barocss/barocss-editor/issues/290), [#495](https://github.com/barocss/barocss-editor/issues/495)의 원래 요구를 따른다. [#494](https://github.com/barocss/barocss-editor/issues/494)의 수용된 로컬 모델 증거를 재사용한다.

Editor 결과물은 실제 원본의 전체 native와 렌더링된 모델, 마지막 루트·중첩 입력, 이력 연산 참조·인덱스, 선택·포커스·스크롤, 현재 권한, 고정 요청·후속 초안을 보존해야 한다. 소스가 존재한다는 사실만으로 실행·통합·인수·출시를 완료로 적지 않는다.

## 실행 순서

| 순서 | 작업 | 결과물 | 시작·진행 조건 | 현재 상태 |
|---|---|---|---|---|
| 1 | [#497](https://github.com/barocss/barocss-editor/issues/497) 읽기 전용 Note 단계의 권한 종료 | 표시된 단계가 캡처 읽기 권한 종료 즉시 닫히는 네 파일 후보와 보존 검사 | accepted local develop 927be205; Workspace의 terminal subscribeRetirement 계약 | 구현·통제된 검사 진행. 기존 Office/Note 호스트는 383ac5ac에 통합됨. 실제 OIDC/API/PG 인수는 남음 |
| 2 | [#449](https://github.com/barocss/barocss-editor/issues/449) 기존 버튼 검증 목록의 mixed receipt 오류 | legacy·native 결과가 함께 있어도 기존 버튼 검증을 재열 수 있는 엄격한 클라이언트 | Integration의 정확한 불변 기준 커밋. 두 Word 파일 소유 범위 | 다음 기존 이슈. 새로운 native 결과를 legacy로 검사해 목록이 실패하는 소스 결함이 보고됨. Editor RED는 아직 실행 전 |
| 3 | #495의 명시적 native2 편집 호스트 연결 | 이미 있는 보호된 target 편집 코어를 실제 Note 호스트와 현재 writer 권한에 연결하는 bounded child | #497 권한 종료 후보 수용, #502 실제 선택 pin 변경 인수, [#503](https://github.com/barocss/barocss-editor/issues/503)의 fresh writer 계약. 기존 이슈와 중복 확인 | 다음 이슈가 없을 때 등록할 후보. 새 이슈·구현·writer grant는 아직 없음 |
| 4 | [#446](https://github.com/barocss/barocss-editor/issues/446) 한 Note 블록의 의견·수정 요청 | 실제 블록 선택, 저장·재열기·위치 찾기, 역사적 버전 및 별도 revision request | durable block locator, codec/history/copy 계약과 현재 feedback 저장 인터페이스 | 조건부 후속. transient SID·동일 문장으로 재연결하지 않음 |
| 5 | [#312](https://github.com/barocss/barocss-editor/issues/312) Note 호스트 문서 | 실제 지원 명령·저장 위치·복구·권한 종료·native 제한을 실행 예와 함께 설명 | 수용된 제품 흐름과 정확한 source/build/consumer 결과 | 실제 지원 범위를 확인한 뒤 기존 이슈를 재사용 |

순서는 현재 확인된 의존 관계를 따른다. 실제 결함이나 인수 실패가 생기면 해당 기존 이슈에서 먼저 고친다. 단순 OPEN 상태, 오래된 마일스톤 또는 과거 제안은 실행 권한과 준비 상태를 대신하지 않는다.

## 1. #497 권한 종료 결과물

### 소유 파일과 인터페이스

Editor 소유는 `apps/note/src/experimental-native2-authenticated-stage.ts`, 해당 `.test.ts`, `apps/note/src/server-workspace.tsx`, `server-workspace-native2-stage.test.tsx` 네 파일이다. 현재 후속 branch는 `codex/497-read-lease-retirement`; 기준은 `927be2053c1d9ee5d2fa5fa84b3e824feed5fff0`이다. 기존 후보 `660829adb64f9d553ef07645bb1ce73b537a9a28`은 보존한다.

Workspace는 `auth-client.ts`, `native2-authenticated-reader.ts`, `main.tsx`, 기존 reader test를 별도 소유한다. private factory와 반환 lease가 `subscribeRetirement(callback): unsubscribe`를 제공한다. 종료는 영구적이다. 이미 종료됐다면 구독 시 동기 호출한다. 구독 해제는 여러 번 호출해도 안전하다. factory는 캡처 로그인 교체·clearSession·토큰 만료·명시 retire·호스트 권한 종료를 알린다. 결과는 자신의 retire와 후속 open 세대 변경도 알린다. 캡처 토큰의 한 deadline timer를 사용한다. Note 소비자는 polling을 하지 않는다.

### 완료로 확인할 행동

1. 실제 현재 권한과 정확한 retained source bytes를 확인한 명시적 동작만 A1/A2/B readonly model을 연다. legacy-v1 nativeSnapshot을 원본 raw bytes로 부르지 않는다.
2. 표시된 결과의 factory 또는 result가 종료되면 소스 이벤트나 새 React 렌더를 기다리지 않고 해당 단계의 모델과 view만 닫는다.
3. 이미 종료된 lease, 읽기·해시 await 도중 종료, 늦게 도착한 이전 요청, 새 단계 교체를 각각 검사한다. 이전 요청의 종료가 새 단계를 닫으면 안 된다.
4. 원본의 전체 raw/native/materialized model, 운영한 이력 entry·연산 참조·인덱스, 마지막 루트·중첩 입력, DOM 선택·포커스·스크롤이 정확히 유지된다. save·receipt·confirm·pending acknowledgement는 발생하지 않는다.
5. unsubscribe, model close, factory retire는 자신의 자원만 한 번 정리한다. 원본은 계속 mounted 상태다.
6. Node22.22/pnpm8.15의 변하지 않은 preflight와 영향받은 native·host 검사가 정확한 후보에서 통과한다. Integration은 동일한 Workspace/Editor 후보를 한 번 조립해 source/compiled desktop과 실제 OIDC/API/privatePG·만료·계정 변경 경로를 확인한다.

첫 통제된 Note-host 실패는 기존 5 PASS/신규 2 FAIL이었다. 종료 알림을 보내도 표시 단계가 남았다. Editor 네 파일 후보 `03592b00d311c95eced49ebfd84180530e41b3b3`에서 영향받은 다섯 파일 84개 검사가 통과했다. Workspace 불변 후보 `4f153865942ed3150193212f000ab0e5d2d1ccdc`를 조립한 `87f356401b58580a2ac382a9eeccaf49390fa2e9`에서 여섯 파일 97개 검사가 통과했다. 전체 preflight가 진행 중이다. 실제 토큰 deadline/clearSession의 화면·API·PG 인수는 Integration이 별도로 실행한다. 결과 위치: `/Users/user/.codex/visualizations/2026/10/09/497-read-lease-retirement-v1`. 첫 RED와 검사 기대 오류를 수정한 중간 실패도 삭제하지 않는다. 이 기록은 원래 #497의 실제 인수를 완료하지 않는다.

## 2. #449 mixed receipt 오류

공유 목록은 기존 button-verification과 native-work 검증 결과를 함께 저장한다. 기존 클라이언트가 모든 행을 legacy receipt로 검사하면 첫 native 결과 뒤 `invalid_receipt`가 발생한다. 다음 exact base는 Integration이 제공한다.

Editor 최초 소유: `apps/word/src/criterion-verification-client.ts`, `criterion-verification-client.test.ts`. native full validator를 공유하려면 기존 `work-result-verification-client.ts`의 정확한 추가 소유 범위를 먼저 합의한다.

완료 기준은 valid legacy-only와 mixed known-native 목록 재열기, 기존 legacy 인증·ID·hash·context 유지, unknown discriminator와 malformed row 거절, current authority·historical receipt 불변이다. 단순 kind 필터로 malformed native 행을 버려 통과시키지 않는다. 첫 RED·수정 후보·검사 로그·정확한 파일 hash를 남긴다. Integration은 실제 버튼 UI·native check·재열기·API/privatePG 회귀를 실행한다. 원래 #449의 모든 조건이 충족되기 전에는 닫지 않는다.

## 3. 다음 native2 편집 이슈의 등록 조건

새 parent는 만들지 않는다. 기존 #495의 아직 빠진 호스트 기능 중 Editor 책임만 bounded child로 등록한다. 기존 보호된 target editing·codec·저장 CAS·fixed request recovery를 다시 구현하지 않는다.

[#503](https://github.com/barocss/barocss-editor/issues/503)은 Workspace가 등록한 mutation transport 선행이다. 캡처 Office 로그인·scope에 묶인 validation POST, snapshot PUT, update-receipt GET과 고정 raw/revision/hash/prior-pin/key를 제공할 예정이다. 현재 Note UI에는 연결되지 않았다. 정확한 불변 API와 실제 인수 결과를 받은 뒤 소비한다.

새 이슈에는 실제 사용자 행동, 현재 accepted base/tree, 정확한 native·host 파일, Workspace writer grant 인터페이스, #502 실제 A의 선택 pin v1→v2/B 불변 결과, Integration runtime 범위, whole native/model 기대값을 적는다. readonly read provenance를 writer 권한으로 사용하지 않는다. dirty/pending/composition·stale authority·revocation·외부 source 변경·저장 응답 유실·후속 초안·재열기 조건을 명시한다. 선행 계약이 준비되지 않았다면 등록·독립 검사 준비와 실제 편집 활성화를 구분한다.

## 매 이슈에서 남길 증거

- 원래 완료 기준과 추가된 bugfix 기준의 대응표.
- 원격 기본 브랜치·이슈 댓글·열린 PR·현재 로컬 통합·독립 branch/base/tree/file lease.
- 첫 실패, 마지막 고정 후보, 실행한 Node/pnpm 버전, 영향받은 검사와 전체 preflight의 실제 exit code.
- 전체 native/raw/pin/definition/model/history/input/selection 및 no-effect 비교. source, compiled, controlled, 실제 권한/API/PG를 각각 기록.
- commit/tree/file hashes, 로그·결과·manifest, 아직 확인하지 않은 조건과 다음 소유자.
- Integration 직접 handoff. 이슈 종료는 원래 조건의 실제 수용 이후. 보류 중에도 선행이 준비된 독립 Editor 작업은 같은 규칙으로 선택한다.

## 유지하는 보류와 경계

#434 object Undo/Redo 보류, #420 Apply unavailable, Research와 Yorkie 정지, 모바일 QA 제외, physical OS IME 별도 기록을 유지한다. #495의 원래 여덟 조건, Goal13과 privacy/account/operator/backup/install/release는 부분 후보에서 완료되지 않는다. 일반 제품 코드는 로컬에 남기며 release는 별도 수용을 따른다.

연결 문서: [Editor 계약](Editor-Ownership-and-Contracts), [제품 전달 지도](Product-Delivery-Map), [Wonffice 운영 모델](Wonffice-Operating-Model).
