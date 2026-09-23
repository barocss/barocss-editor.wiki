# MR-39 — 기발행 곡 가사 정정 뒤 Musixmatch·Spotify 표시 대조

확인일: **2026-09-23 UTC**. 질문: **미국 영어권 독립 음악 레이블이 기발행 곡의 승인 가사 한 곳을 바로잡은 뒤 Musixmatch 전송본과 Spotify 데스크톱·웹 표시를 검수하는 일에 별도 구매 이유가 있는가?** 범위는 레이블이 권한을 가진 한 곡의 **가사 문구** 정정이다. 가사 타임스탬프, 다른 스트리밍 서비스, 일본은 별도 범위다. 기준 원격 `main`: `41df1b8618d395d998de4402dee67760fdd564fa`. 고객 인터뷰·업무 관찰·유료 실험·공급자 계정 실행은 각 **0건**이다. 공개 가사 원문은 복제하지 않았다.

**판단 제안:** Spotify가 안내하는 Musixmatch Pro 무료 수정·전송 경로와 Spotify 플레이어 자체 확인이 강한 대안이다. 별도 가사 수정·배포 유료 상품은 **보류**한다. 레이블 안에서 승인판, 전송 시각, 실제 표시 및 예외를 함께 검수하는 일이 반복되고 기존 표보다 비용을 줄인다는 고객 증거가 나올 때에만 검수 기록을 후보로 둔다. [MR-24](Market-Research-2026-09-23-24)는 유통사 메타데이터의 **곡 크레딧** 수정·스토어 표시다. 가사 공급자 경로, 승인 원문 및 지역·기기별 표시의 이번 질문과 구분한다. 새 alpha 필수 조건으로 추가하지 않는다.

## 고객·시장 근거

| 단계 | 확인 사실·공급자 주장 / 추론·가정 |
| --- | --- |
| 사용자·구매자 | **가정:** 레이블 릴리스 운영자가 권리자 승인 가사판을 받고, 인증된 아티스트/팀이 Musixmatch Pro에서 정정하며, 운영 책임자가 검수 비용을 승인한다. Spotify는 레이블/관리 회사와 연결된 이메일이 Musixmatch 인증을 도울 수 있다고 안내한다. 실제 레이블 권한, 공동 저작 승인, 업무·예산 책임자, 빈도는 **미확인**이다. |
| 반복 업무 | **가설:** 오류 접수→권리자/레이블의 정확한 문구 승인→곡·가사판 확인→Musixmatch 수정·Send→사전에 정한 미국 Spotify 데스크톱·웹 화면에서 반영/미반영/표시 불가 기록→예외 재확인. 정정이 드물면 별도 도구 가치가 약하다. |
| 현재 대안 | [Spotify의 가사 관리 안내](https://support.spotify.com/us/artists/article/managing-your-lyrics-on-spotify/)는 Musixmatch가 Spotify 가사를 라이선스·동기화하며, 인증받은 아티스트가 Musixmatch Pro **무료 플랜**에서 추가·편집·동기화할 수 있다고 설명한다. Pro의 Roster→Lyrics→Send가 수정 경로다. 곡이 목록에 없으면 수동 추가가 가능하고 표시까지 최대 48시간, 수정 뒤 Spotify 반영은 며칠 걸릴 수 있다는 공급자 안내다. 미국 영문 안내이며 고객 계정·실제 지연은 미검증이다. 이 가격 조건은 레이블의 Wonffice 지불 의사나 우리 매출이 아니다. |
| 관측 제약 | [Spotify의 가사 보기](https://support.spotify.com/us/article/lyrics/)는 무료·Premium 양쪽에서 가사를 볼 수 있지만 곡·기기·시장·권리 계약에 따라 제공 여부가 달라질 수 있다고 한다. 데스크톱·웹 플레이어에는 가사 보기 경로를 안내한다. 따라서 ‘안 보임’을 곧 정정 실패로 판정할 수 없다. 일본은 [Spotify 가사 관리 안내](https://support.spotify.com/us/artists/article/managing-your-lyrics-on-spotify/)상 PetitLyrics 경로여서 이번 미국 Musixmatch 과제와 합치지 않는다. |
| 기존 경쟁·구매 이유 | 무료 Musixmatch Pro+Spotify 플레이어+기존 표/체크리스트가 기준 대안이다. **추론:** 승인판과 공개 표시의 불일치가 여러 담당자 사이에서 반복될 때만 별도 검수 기록의 후보 가치가 있다. 고객의 실제 고통, 사용 의사, 가격 제안 반응, 결제는 모두 **미확인**이다. |

공식 출처 확인일은 **2026-09-23 UTC**, 조사 지역은 **미국 영어권**, 계정·권리 조건은 실제 레이블에 확인하지 않았다. Spotify 안내의 Musixmatch 무료 플랜은 가사 자체 편집 조건이며, 팀 검수·지원·보존까지 무료로 제공한다는 뜻은 아니다. Spotify Premium의 자동 카탈로그 연결은 선택 기능이며 정정 자격과 혼동하지 않는다. 공급자 문서 간 확인한 범위에서 충돌은 없다. 향후 계약·계정 동작이 다르면 그 차이를 남기고 판정을 보류한다.

## 도입 위험

기준 main의 [Note 편집기 생성](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/packages/office-note/src/note-kit.ts#L155)은 승인 문구를 적는 **초안 편집** 후보이며, [Note 교환 코드](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/packages/office-note/src/note-exchange.ts)는 문서 교환 경계다. 확인한 `apps/`, `packages/`, `docs/`에서 `lyrics`, `Musixmatch`, `Spotify` 검색 결과가 없었다. 이 검색 범위에서 가사 공급자 인증·전송·수신 상태 조회·플레이어 표시 검수를 재사용할 기능으로 확인하지 못했다. 다른 이름의 호스트 연동이나 외부 운영 계정까지 없다고 단정하지 않는다. [#337](https://github.com/barocss/barocss-editor/issues/337)의 수동 전달 기록은 제안 단계이며 실제 공급자 반영 증명이 아니다. [#294](https://github.com/barocss/barocss-editor/issues/294)는 공개 SDK 도입 추적이지 음악 연동 승인 근거가 아니다.

공개 npm 메타데이터는 `@barocss/office-note`, `@barocss/office-site` 모두 **0.1.2 / MIT**(`latest`, 2026-09-23 UTC 확인)다. 저장소 `package.json`의 0.1.0과 npm 0.1.2는 별도 버전 표시다. npm tarball의 설치·기능 동작 동일성은 시험하지 않았다. 공개 [MIT 라이선스](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/LICENSE)는 상용 사용을 허용하며 편집기 코드 자체를 독점 요금 근거로 삼지 않는다. 실제 상품에는 승인권한·저작권 취급, 안전한 보관/삭제, 접근 제어, 공급자 계정, 수동 재확인, 교육·지원 비용이 생긴다. 가사를 공개 Wiki·이슈·계측 이벤트에 넣지 않는다.

**도입 경로 제안(미실행):** PM이 적격 레이블의 과거 비민감 정정 한 건 또는 합성 문구를 동의하에 확보한다. 실제 가사 원문은 승인된 비공개 장소에서만 다루고 공개 기록에는 항목 코드·일치 상태만 남긴다. Musixmatch 인증 여부, 미국 플레이어에 가사가 보이는지, 반영 전후에 어떤 위치를 볼지를 사전 고정한다. 무료 Pro+체크리스트를 기준으로 같은 종료 조건의 검수 기록을 비교한다. 이번 조사로 실제 가사 수정·계정 연결·고객 연락은 하지 않는다.

**출시 시점 영향:** Spotify의 [가사 관리 안내](https://support.spotify.com/us/artists/article/managing-your-lyrics-on-spotify/)는 인증 회신을 수 영업일, 누락 곡 추가를 최대 48시간, Spotify 변경 표시를 며칠로 안내한다(2026-09-23 UTC 확인). 이는 공급자 설명이며 레이블의 제출→공개 완료 SLA가 아니다. 권리·시장·기기별 가사 제공 차이도 [보기 안내](https://support.spotify.com/us/article/lyrics/)에 따른다. 실제 레이블 발매·홍보·정정 마감은 **미확인**이다. PM은 고객 과제 설계 직전 및 외부 출시 판단 직전에 무료 플랜·인증·지연·표시 지역 조건을 재확인하고 고객 일정을 별도로 수집해야 한다.

## 미검증 가설·과금·중단

- **사용 가설:** 승인판·Send·실제 표시 대조의 누락과 재작업이 레이블에서 반복되고, 추가 기록이 무료 Pro+표보다 총시간·오류를 낮춘다. 실제 빈도·시간·누락은 미확인이다.
- **구매 가설:** 레이블 예산 책임자가 검수·지원·보존에 비용을 승인한다. 구매권자, 조건이 명시된 제안 반응, 결제·갱신은 미확인이다. Spotify/Musixmatch 공개 무료 조건도 지불 의사 증거가 아니다.
- **과금 후보:** 반복 팀 업무가 입증될 때 팀 검수/운영 지원 이용료 또는 도입 지원비. 가격은 정하지 않는다. [#296](https://github.com/barocss/barocss-editor/issues/296)에서 원가·구매 응답을 먼저 확인한다.
- **비용 민감도:** `기존 총비용 = 승인·권리 확인 + Musixmatch 편집/전송 + Spotify 재확인 + 예외 해결 + 현재 표 비용`; `후보 총비용 = 승인본 이관 + 접근/보관 + 검수 입력 + 공급자/플레이어 확인 + 교육/지원 + 요금`; `순편익 = 기존 총비용 − 후보 총비용`. 정정 건수, 승인자 수, 재확인 횟수, 공급자 지연, 기기/지역의 검사 불가, 지원 시간을 변수로 둔다. 숫자 입력이 없어 손익분기점·시장 규모·우리 매출은 계산하지 않는다. 권리·지역 때문에 가사가 없는 항목은 절감 성공에 넣지 않는다.
- **중단:** 무료 Pro+체크리스트가 같은 정확도로 더 싸게 끝나거나, 승인권한이 불명확하거나, 표시를 관측할 수 없거나, 보안·권리·지원 원가가 절감액을 넘으면 보류한다. 새 인증·전송·모니터링은 Product Master PM에 **범위 변경 제안**만 한다. 조사로 구현·가격·출시를 확정하지 않는다.

## 성과 측정 제안

[#289](https://github.com/barocss/barocss-editor/issues/289), [#294](https://github.com/barocss/barocss-editor/issues/294), [#297](https://github.com/barocss/barocss-editor/issues/297), [측정 계약](Measurement-Contract)을 재사용한다. 실제 과제 전에 PM이 대상·기간·합격 기준을 고정한다. 분모 0은 0%가 아니라 **미확인**이다. 저장/Send 클릭은 Spotify 표시 완료가 아니다.

| 지표 | 집단·기간·분자 / 분모 | 자료 출처·담당 역할 제안 |
| --- | --- | --- |
| 독립 업무 완료 | 동의받은 적격 레이블의 과거 정정 과제, 한 정정 회차. 도움 없이 승인→수정 상태→사전 지정 표시 확인/예외 기록까지 완료 / 시작한 적격 과제 | 비식별 과제표·관찰, UX/QA·PMF. 실패·도움도 분모 유지 |
| 표시 일치 | 미국 데스크톱·웹의 사전 지정 적격 관측 위치에서 승인판과 맞는 항목 / 사전 지정한 **표시 가능·검사 가능한** 항목. 표시 불가·미관측 별도 수 | 비공개 승인판의 항목 코드, 공급자 Send 시각, 허가된 플레이어 확인. 레이블 운영자·QA |
| 첫 가치 시간·원가 | 승인 시각부터 일치/예외 판정까지의 경과와 건당 지원·교육·재확인 원가; 같은 종료 조건의 기존 방식과 비교 | 동의한 작업/지원 기록, UX·Support·PMF |
| 실제 사용·반복 | 합의 기간 중 다음 적격 정정에 실제 사용한 팀 / 시험 사용에 동의하고 정정 기회가 온 팀; 후속 기회에 재사용한 초기 활성 팀 / 후속 기회가 온 초기 활성 팀 | 비식별 실제 업무 기록, PM·PMF. 업무 기회 없음·무응답 별도 |
| 제안→결제·유지 | 동일 조건 제안 뒤 결제 확인 구매자 / 제안 받은 적격 구매자; 갱신 결제 팀 / 갱신 시점 도래 유료 팀 | 허가된 제안·결제·환불 기록, PM·사업 담당. 실제 배정 미확인 |

출시 후 같은 집단·빌드·기간의 실제 사용·전환·유지 자료가 생기면 위 가설과 결과를 비교해 **유지·수정·보류** 이유를 남긴다. 지금은 그런 자료가 없다.

## 상태·인계·출처

- **준비 완료:** 미국 Spotify 공식 자료, 기준 main/npm 기능 경계, 대안·비용식·중단 조건의 공개 조사. 이는 **조사 상태**다.
- **미완료:** 실제 레이블 과제, Musixmatch 계정·Spotify 표시 확인, 기준 방식 대비 시간·원가 비교.
- **미확인:** 적격 고객·권리/계정 접근, 빈도, 사용자·구매자·사용/지불 의사, 고객 일정, 실제 참여자·증거 확보 담당 배정. #289·#326 assignee는 조회 시 각 0명이며 조직 전체의 담당 부재로 단정하지 않는다.
- **해당 없음:** 이 연구에서 가사 편집/전송, 청구·계약·고객 연락, 제품 구현·전체 출시 승인.

**#289 후속 과제 제안(미실행):** 목적은 무료 Pro+Spotify+표 대비 승인판·전송·표시 검수 기록의 증분 가치 판정. 범위는 PM이 동의받은 적격 레이블의 비민감 과거 정정 한 건 또는 합성 과제. 완료 기준은 승인 항목/곡 판본/Send 시각/미국 데스크톱·웹 일치·불일치·표시 불가를 구분하고 도움·재작업·지원 시간을 남기는 것이다. 검증 방법은 같은 자료·종료 조건에서 기존 방식과 후보의 총시간·오판·복구/지원 원가 비교다. 공급자 계정 수정이나 고객 접촉을 이 제안으로 승인하지 않는다.

다음 **담당 역할 제안**은 Product Master PM(참여자·접근·증거 확보 담당의 실제 배정과 범위 판단), PMF(가설 판정), UX/QA(관찰), 레이블 권한자(가사 승인), Support(원가)다. 실제 사람 배정 근거는 확인하지 못해 PM 인계로 남긴다. 기술 출시 추적은 [#322](https://github.com/barocss/barocss-editor/issues/322)다. 제품 전체 출시 준비는 **미확인**이다.

**출처 장부:** [Spotify for Artists 가사 관리](https://support.spotify.com/us/artists/article/managing-your-lyrics-on-spotify/), [Spotify 가사 보기·제공 차이](https://support.spotify.com/us/article/lyrics/), [기준 main Note 편집](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/packages/office-note/src/note-kit.ts#L155), [기준 main Note 교환](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/packages/office-note/src/note-exchange.ts), [MIT](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/LICENSE), npm 공개 `@barocss/office-note`·`@barocss/office-site` 메타데이터(0.1.2/MIT, 2026-09-23 UTC 확인). 모두 공개 자료다. 가사 원문·고객 식별자·비공개 계약은 기록하지 않았다.

다음 질문 후보: **독립 게임 팀이 Steam의 기발행 공지 본문을 정정한 뒤 스토어 공지와 자체 웹 공지의 표시를 대조할 구매 이유가 있는가?** MR-08·MR-36과의 중복을 먼저 확인한다. 실제 고객 접근 근거가 나오면 공개 후보보다 #289 고객 과제를 우선한다.

연구·게시 완료: **2026-09-23T09:10:47Z**. 기준 main `41df1b8618d395d998de4402dee67760fdd564fa`. Wiki 본문·색인 최초 게시 커밋 `9cee321d42ffb5797d917bc017b506d18e74a81b`의 작성자·커미터는 모두 `easylogic <cyberuls@gmail.com>`이다. [#326 연구 댓글](https://github.com/barocss/barocss-editor/issues/326#issuecomment-5792111154)과 [Discussion #287 판단 댓글](https://github.com/barocss/barocss-editor/discussions/287#discussioncomment-18564560)은 작성자 `easylogic`을 확인했다. 실제 고객 수요·유료 전환은 **미확인**이다.
