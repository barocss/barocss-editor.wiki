# 네 제품의 비공개 자산 소비자 검사 계약

관리자: Execute Storage. 준비일: 2026-10-10, 한국 시간. 대상: 기존 [#416 Site](https://github.com/barocss/barocss-editor/issues/416), [#509 Word](https://github.com/barocss/barocss-editor/issues/509), [#510 Slides](https://github.com/barocss/barocss-editor/issues/510), [#511 Note](https://github.com/barocss/barocss-editor/issues/511).

이 문서는 원래 완료 기준에 대응하는 source/fixture/interface 준비다. 아래 실제 제품·권한·장애 검사는 아직 실행하지 않았다. 독립적으로 계산한 기존 fixture의 바이트 수와 SHA256만 이번 준비에서 확인했다. 기존 consumer 네 이슈를 재사용한다.

## 고정 입력과 책임 경계

- #412 source candidate: `1e6f4b9229cf8c871e52fbf8dff0a1bb2a83fb51`, tree `d8918c41e5cd911d0fdba45635737e929daca3c6`. branch와 기존 첫 실패 기록을 보존한다.
- 이번 local develop 확인: `c7d91d9f1a4a6999be55b4d8057193fdc26e2083`. #503 source/controlled/build successor와 genuine mutation 인수는 별도다. 현재 serial priority는 Root의 #503 writer fixture이며 #412 wiring은 안전한 checkpoint 뒤의 다음 후보다.
- #513 copy source: `bebff553310820884f3bad223d99a79c8d3a620c`; host successor: `9b43b55fbe49e0548c0954a48c126a0253908d4b`. 둘 다 source preparation이며 genuine 통합 인수는 아직 남아 있다.
- Storage는 asset DTO·byte/hash·attempt/failure 계약과 이 fixture 표를 관리한다. Editor는 제품 native mapping/model/target lifetime/export 파일, Workspace는 현재 Office identity/host/document transport 파일을 맡는다. 정확한 product 파일 범위와 private interface 합의가 source 변경 전에 필요하다.
- Integration은 migration/package/config/policy/local develop과 shared API/PG/OIDC/browser/private-object 실행 자원을 단독 관리한다. 이 준비는 source checkout 복구, 공유 runtime 실행, 새 file lease 또는 priority 변경을 수행하지 않는다.

## 기존 #412 입력·출력

검사 준비는 [기존 asset contract](Private-Document-Assets-Contract)와 정확한 candidate source를 사용한다.

| 경계 | 입력 | 성공 결과·대조 |
| --- | --- | --- |
| asset upload | 기존 document ID, 현재 인증된 요청, raw Buffer, Content-Type, x-asset-kind=image, 고정 x-asset-attempt-key. query/filename/bucket/object path/owner 권한 필드를 보내지 않는다. | AssetReceipt의 assetId/documentId/kind/mediaType/byteCount/sha256/status. 실제 upload 성공은 객체 재읽기·해시 비교와 ready DB commit 뒤에 반환한다. HTTP 201만 보고 전체 문서 saved로 표시하지 않는다. |
| ready read | 현재 인증된 tenant/document/asset exact GET | 원본 바이트와 receipt hash/count 비교. image Content-Type, nosniff/no-store. browser에 bucket/object key/credential을 전달하지 않는다. |
| document creation | 제품의 기존 고정 create/copy/import intent와 현재 source/destination 권한 | 실제 대상 document 생성 receipt를 복구·확인한다. #412 upload는 기존 문서가 필요하다. 생성 성공은 자산 참조까지 확인된 복사 성공과 구분한다. |
| native binding | ready destination asset identity, declared supported native mapping, 현재 target lifetime | full native fields와 원래 참조 의미를 보존한다. rendering URL은 일시적 표현이며 저장 identity/권한이 아니다. |
| snapshot | 기존 현재 권한·expectedRevision·고정 snapshot 시도 | 확인된 snapshot receipt/canonical raw readback. 생성→자산 ready→참조 연결→snapshot 확인을 모두 마쳐야 whole saved/copied를 표시한다. |

브라우저 요청 capability는 기존의 검증된 host에서 받아야 한다. 임의 principal/token/fetch, receipt JSON이나 URL을 새 권한으로 취급하지 않는다. 이 표는 새 wire protocol이나 public SDK hash 정의가 아니다.

## 독립 byte/hash seed

입력은 #412 candidate의 `apps/office-service/test/document-asset-store.test.ts`에 있는 기존 base64 fixture다. 2026-10-10 Python 표준 라이브러리로 Git commit의 바이트를 직접 decode하고 SHA256을 계산했다. DB·S3·브라우저 검사 결과는 아니다.

| seed | media type | 원본 byte count | 원본 SHA256 |
| --- | --- | --- | --- |
| png | image/png | 70 | c414cd0e204de974f73753c7e28d7638e7b3691bb8b1a2bab6b25bb7fed7ce77 |
| jpeg | image/jpeg | 207 | 78c75ba679f1b2a34500516d16491333ce503806d2cd7fac0a243eef57f7686f |
| gif | image/gif | 49 | 800490d47fb9cf61e1c3a3b4d25e515f92b8b2a48f69afa2b2f2ee9c2a0bc946 |
| webp | image/webp | 96 | 2d9f3340a9b5f4fcd3939d81452459c6be37b6dddd715c92d84ae68a1363b7db |

각 실제 campaign은 원본 seed, API 회수 바이트와 실제 객체 저장소 회수 바이트의 count/hash를 별도로 계산한다. native envelope SHA256, asset SHA256, create/update request correlation hash, static export 파일 SHA256을 각각 이름 붙여 기록한다. 서로 같은 digest라고 가정하지 않는다.

실제 준비 artifact: `/Users/user/.codex/visualizations/2026/10/10/412-consumer-fixture-preparation-v1/manifest.json`과 같은 폴더의 `seed.png`, `seed.jpeg`, `seed.gif`, `seed.webp`. Manifest SHA256: `624577523064d3630b0dfa7ec095aa0587851b9c5ef89c2db9b939c4f128dfe8`. 기존 commit의 seed를 decode하고 모든 파일을 다시 읽어 원본 bytes/count/hash를 비교했다. 상태는 PREPARATION_ONLY이며 full native fixture와 실제 UI/OIDC/API/PG/S3 campaign은 미실행이다. 이 manifest version/hash는 fixture artifact 식별이며 public SDK/wire hash 계약이 아니다.

## 제품별 full native fixture

각 제품은 A=정상 작은 이미지, B=같은 이미지 바이트를 가진 서로 다른 native 위치/참조, C=지원하지 않는 입력을 보존한 거부 fixture를 준비한다. 실제 raw source와 independently declared expected destination/export 전체를 private 파일로 보존하고 각각 해시를 기록한다.

| 제품 | full source에서 반드시 비교할 요소 | 복사·출력의 독립 기대값 |
| --- | --- | --- |
| Site | page/path, page와 dataset 이미지, resource ID/name/label/dimension, nested rich body, carried 참조, supported component 구조 | 기존 copy 규칙에 따른 대상 ID/참조 매핑과 original source 보존. 단일 page와 다중 page static/native 출력, 이름 충돌에서도 모든 필요한 이미지 바이트 |
| Word | 전체 native text/marks/attrs, image native identity/src/alt, supported layout/crop/caption, 주변 글 | 새 document에 연결된 자산과 지원 copy 변환. image 원본 hash가 같은 self-contained native file; local 5 MiB와 server 4 MiB 한도 차이 |
| Slides | image object와 image paint fill, slide/object IDs, placement/crop/paint, component/layout/master/connector 참조, full text와 presenter notes | 새 deck의 대상 자산과 declared native identity 변환. unsupported 위치를 silent drop하지 않고 supported native/playback와 independent native download 검증 |
| Note | picture/block identity/src/alt, root/nested body/attrs/marks와 supported unknown fields; native2이면 full ordered schemaBundle/pins/definitions/digests | 실제 지원 native mode를 선언. 기존 self-reference/page copy 변환 외에는 schema identity 보존. 새 Note 자산과 full native envelope를 가진 independent native file |

새 문서 ID/page ID·지원 self-reference remap·명시적 title 변경 등 copy 변환은 사전에 기대값으로 선언한다. 그 때문에 바뀌는 destination raw를 source raw와 무조건 동일하다고 요구하지 않는다. source 원본은 그대로 유지해야 한다. image original bytes는 위치·crop·native ID 변화와 별도로 byte-equivalent여야 한다. 문자열 일부, node count, normalize한 tree만으로 full native 보존을 통과시키지 않는다.

## 정상·거부·부분 실패 기대값

아래 case ID는 검사 기록의 식별자이며 실행한 테스트 수가 아니다. 각 consumer의 원래 기준에 연결한다.

| case | 실제 경계와 입력 | 요구하는 canonical/native 결과 |
| --- | --- | --- |
| N1 writer insert/reopen | 실제 UI+OIDC+API+PG+private object, source seed 삽입·저장·reload | exact original byte/hash와 full native/참조 유지. 주변/nested text 편집이 이미지를 잃지 않음 |
| N2 independent reader | 별도 profile의 현재 허용 reader, writer cache 없이 reopen/view | 같은 ready 바이트. viewer mutation/upload 거부. 선언한 shared asset 수와 distinct native identity를 유지 |
| N3 new-document copy | fixed source raw/revision/bytes, source-read와 destination-create/write, 기존 copy 경로 | distinct destination과 destination-bound ready assets, current reader reopen, source full preservation. source asset ID/URL이 대상 권한이 아님 |
| N4 independent export | 현재 권한으로 필요한 바이트를 모두 resolve, service 없이 native/static reopen | full supported artifact와 original image hash, private URL/token/cookie/credential 없음. Site 출력 이름 충돌·단일 page coverage 포함 |
| R1 authority refusal | viewer write, 다른 tenant/document/asset, expired/revoked/no membership, operator-only | 적절한 refusal과 hidden bytes 비노출. dispatch 전 거부 case는 DB/object/native no-effect를 독립 확인 |
| R2 admission refusal | wrong media/body, damaged structure, SVG/HTML inline, empty/over-limit, client owner/path/bucket fields | ready 자산 없음. source/local original과 draft 보존. asset 4 MiB와 native snapshot/global JSON limits를 각각 검사 |
| R3 target replacement | account/document/root/block/runtime 교체·삭제·dispose와 late completion | 새 target native/input/selection/history가 바뀌지 않음. owned rendering URL 해제. 이미 시작한 server 쓰기의 rollback을 약속하지 않음 |
| P1 create lost ACK | 기존 destination create의 응답 유실·동일 고정 재시도·기존 receipt recovery | 같은 대상 identity/receipt. 자산 upload 전 existing destination 확인. extra destination 생성이나 early copied 상태 없음 |
| P2 object failure | absent/failed put, mismatch length/hash, read missing/corrupt object | truthful pending/failed/unavailable, ready 성공 없음. source/draft/object/attempt 증거 유지 |
| P3 binding/snapshot failure | asset ready 뒤 native 적용 거부·snapshot CAS conflict/commit failure·lost ACK | asset ready를 whole saved로 바꾸지 않음. later draft와 fixed snapshot/native 상태를 보존하고 exact 결과만 확인 |
| P4 restart/requalification | 같은 DB/object를 사용하는 API OS restart, browser reload/new current login | exact original attempts/receipts와 current authority를 다시 확인. historical DATA만으로 submit brand/native/write/asset 권한을 복원하지 않음 |
| P5 partial copy/current retirement | 각 생성/asset/binding/snapshot 단계에서 fail/revoke/retire/held reply | full source/copy draft/fixed attempt와 부분 대상 상태 유지. dispatched write가 commit했을 수 있는 uncertain 결과를 기록하며 새키/자동 재전송/삭제/중복 ready를 만들지 않음 |

R1/R2의 predispatch no-effect와 P5의 entered-write uncertain outcome을 혼동하지 않는다. source-read와 destination server authority도 하나의 atomic ACL 검사가 아니다. 판정은 실제 요청 dispatch, receipt/currentness, 독립 canonical before/after를 함께 기록한다.

## #511 native2 복사에서 재사용할 #513

native2 copy를 지원할 때만 기존 #513을 입력으로 재사용한다. #513의 source/controlled 준비를 accepted runtime으로 표시하지 않는다.

- 기존 factory는 `createAuthenticatedNative2Copy()`, host seam은 `noteCopyLeaseFactory(tenantId, workspaceId, binding?)`이다. 기존 private `open(scope)`는 complete captured source와 `prepare({title,idempotencyKey})`, `submit(attempt)`, `recover(attempt)`, currentness/retirement를 제공한다. client/host lifetime은 opaque attempt를 보호한다.
- 기존 create는 같은 tenant/workspace의 `POST /note-native2/documents`, `importMode:new-page-copy`, format Note/version2를 사용한다. 새 create protocol, caller token/fetch/role, 별도 copy store/UI를 만들지 않는다. 현재 sourceId는 caller DATA이고 create receipt는 server-attested source provenance가 아니다.
- `Native2CopyReceipt`의 operation/idempotencyKey/requestHash/document/snapshotText는 정확한 기존 요청과 native copy 결과에 상관되어야 한다. 기존 private request hash domain을 asset SHA256이나 확정 public SDK hash로 바꾸지 않는다.
- 생성 receipt의 independent document/page/documentKey·revision과 full native/bundle은 첫 단계 결과다. 대상 asset ready→compatible native reference binding→기존 현재 write/CAS에 따른 final snapshot receipt/readback까지 별도로 확인한다. mapping이 selected schema에 맞지 않으면 block하거나 기존 명시적 adoption을 사용한다. pin/unknown native field/legacy 변환을 몰래 바꾸지 않는다.
- `recoverOriginal(input)`의 새-login 경로는 기존 create receipt의 GET-only historical DATA를 재확인한다. 이는 기존 private submit attempt, 최신 native head, asset upload/current write capability가 아니다. 이후 대상의 현재 document 권한과 applicable accepted writer boundary를 다시 확인한다. 현재 호출이 이미 서버에 들어갔으면 retirement 후에도 commit할 수 있으므로 original uncertain operation과 later draft를 유지한다.

## 직접 owner interface checkpoint

| 실제 owner | 합의할 입력·출력 | 현재 상태 |
| --- | --- | --- |
| Storage ↔ Integration | immutable #412 code/DTO/attempt, exact migration/export/config/registrar transaction, 실제 ready/read 객체 대조와 실패 위치 | candidate 보존. #503 안전 checkpoint 뒤 source wiring/실제 resources 조정 필요 |
| Storage ↔ Editor | full native fixture/expected transform, ready asset mapping, current target lifetime, native/export 완전성 | 준비 문서. 각 product exact files와 mapping은 직접 합의 전 미확정 |
| Storage ↔ Workspace | 현재 verified host request/document create/update/recovery, account/document lifetime, #511 지원 native mode | #513 source/host seam 확인. 실제 bridge/policy/authority join과 accepted dependencies는 미검증 |
| Integration ↔ 실제 campaign | protected current actor/source/destination, canonical before/after, stage failure/held reply/control, 같은 DB/object restart | owner가 실제 실행 자원과 control을 제공한 뒤 실행. 가짜 backend/authority/global을 만들지 않음 |

실제 실행 기록에는 case ID, complete source/expected artifact hashes, original/request/native/object/export digest 이름, stage별 fixed key/receipt/revision/identity, 명령과 exit code, 실제 권한/dispatch 상태, canonical before/after, 남은 draft/uncertain evidence를 남긴다. private fixture·credential은 공개 Wiki/Issue에 복사하지 않는다.
