# MR-24 — 독립 음악 레이블의 곡 크레딧 정정과 플랫폼 확인

조사·출처 확인: **2026-09-23 UTC**. 범위: **영어권 독립 음악 레이블이 이미 배포한 곡의 크레딧 한 건을 정정하고 적용 가능한 스트리밍 채널의 표시를 확인하는 일**. 기준: 원격 `main` `94a9496826d0ea5b1cd06714ff4da45aef7ec8af`. 질문: **이 업무에 Wonffice를 별도로 구매할 이유가 있는가?** 이 회차는 공개 자료·소스 조사다. 고객 인터뷰·업무 관찰·유료 실험·외부 계정 실행은 각 **0건**이다. 조사 **준비 완료**는 제품 출시 준비 완료가 아니다. 기술 출시 추적은 [#322](https://github.com/barocss/barocss-editor/issues/322)다.

[MR-07](Market-Research-2026-09-20-07)의 팟캐스트 대본·챕터 출판과 달리, 이번 질문은 유통사에 전달한 **음악 크레딧의 수정 허용 범위와 실제 스토어 표시**다. 한 곡이 여러 유통사에 동시에 제출된다고 가정하지 않는다.

## 고객·시장 근거

**업무·구매자 가설.** 레이블의 릴리스 운영 담당자가 참여자 이름·역할의 승인 근거를 확인하고, 계약한 유통사에서 정정을 요청한 뒤, 적용 대상 스토어에 표시된 크레딧을 대조한다. 레이블 대표 또는 운영 예산 책임자가 비용을 승인할 수 있다. 실제 레이블의 담당자, 정정 빈도·소요 시간, 권한·예산·구매자는 **미확인**이다. 수정이 드물거나 유통사 화면과 수동 표로 충분하면 별도 구독 가치가 약하다.

| 구분 | 2026-09-23 확인한 공식 근거·지역/조건 | 이 질문에 대한 해석과 한계 |
| --- | --- | --- |
| 스토어의 입력 경로 | [Spotify의 song credits 안내](https://support.spotify.com/cd-sw/artists/article/song-credits/)는 레이블·유통사가 보낸 메타데이터로 크레딧을 표시하고, 오류는 그 공급자에게 재전송을 요청하도록 한다. 수신한 갱신은 보통 **7일 이내** 표시된다고 한다. 일부 유통사는 크레딧을 지원하지 않는다. 영어 공개 안내, 특정 계정/지역 결과 미검증. | Wonffice의 문서 편집만으로 Spotify 표시를 바꿀 수 없다. 7일은 Spotify **수신 뒤** 안내이며 유통사 접수부터의 보장이 아니다. |
| 이미 있는 수정 수단 | [DistroKid의 크레딧 추가 안내](https://support.distrokid.com/hc/en-us/articles/360013533774-Adding-Producer-and-Songwriter-Credits-or-Liner-Notes-to-Your-Songs)는 대시보드에서 곡 크레딧을 입력해 이를 받는 서비스로 보내는 절차를 설명한다. [표시 지연 안내](https://support.distrokid.com/hc/en-us/articles/360015647313-Why-Aren-t-My-Credits-Showing-in-Streaming-Services)는 수락하는 서비스에서 **1~2주** 걸릴 수 있고 표시 범위가 서비스마다 다르다고 한다. 영어 공개 안내, 플랜·지역·실계정 조건 미확인. | 단순 입력·전송은 기존 유통사 업무다. DistroKid의 1~2주와 Spotify의 수신 후 7일은 시작점이 달라 하나의 완료 SLA로 합치지 않는다. |
| 유통사별 수정 제한 | [CD Baby의 배포 뒤 변경 표](https://support.cdbaby.com/hc/en-us/articles/204469029-What-changes-can-I-make-to-my-release-after-delivery)는 songwriter 이름/출판사 및 producer/remixer 등 일부 크레딧을 배포 뒤 변경할 수 없다고 한다. FastForward 사용도 예외가 아니다. [TuneCore의 변경 안내](https://support.tunecore.com/hc/en-us/articles/115006498927-How-do-I-make-changes-to-my-release)는 일부 songwriter/contributor 항목 수정을 허용하지만 모든 스토어의 반영을 보장하지 않는다. 영어 공개 안내, 상품·계정별 실행 미검증. | 모든 유통사·스토어의 정정을 약속할 수 없다. CD Baby에서 금지한 변경을 Wonffice가 우회한다는 제안은 하지 않는다. TuneCore의 재배포는 새 UPC·비용·기존 댓글/리뷰/플레이리스트 손실을 수반하므로 자동 대안이 아니다. |
| 공급자 가격 | [CD Baby의 공개 요금](https://cdbaby.com/cd-baby-cost/)은 싱글 **USD 9.99**, 앨범 **USD 14.99**의 일회 배포료와 디지털 배포 수익의 **9%**를 표시한다. [FastForward 안내](https://support.cdbaby.com/hc/en-us/articles/31271998884109-What-is-FastForward)는 선택형 **USD 29.99**의 검토·전달·우선 지원 서비스다. 영어/USD 공개 조건, 세금·지역·계약 차이 미확인. | FastForward는 금지된 크레딧 정정 수단이 아니다. 이 가격은 유통사 서비스 조건이며 Wonffice 지불 의사·매출 증거가 아니다. |
| 구조화 표준 | [DDEX의 artist roles·DisplayCredits 안내](https://kb.ddex.net/implementing-each-standard/best-practices-for-all-ddex-standards/guidance-on-contributors,-artists-and-writers/artist-roles-and-displaycredits/)와 [RIN FAQ](https://kb.ddex.net/implementing-each-standard/recording-information-notification-(rin)/rin-faq/)는 역할·표시 크레딧과 녹음 정보 교환의 구조를 설명한다. 국제 표준 안내, 실제 유통사 연동 범위 미확인. | 자유 텍스트 초안은 표준 필드·유통사 계정·권리 승인·스토어 반영의 대체물이 아니다. 구현 제안은 고객 검증 뒤 별도 범위 결정이 필요하다. |

**판단 — 추론.** DistroKid·TuneCore의 허용된 수정 자체는 이미 대안이 있다. CD Baby의 일부 크레딧은 수정할 수 없어 편집기가 결과를 보장할 수 없다. 남을 수 있는 가치는 **승인한 사람/역할/표기와 근거 버전, 유통사 제출 상태, 적용 가능한 스토어의 실제 표시와 예외를 기록하는 내부 대조 업무**다. 그 비용과 구매 의사는 확인되지 않았다. 따라서 크레딧 정정·전 채널 동기화를 첫 alpha의 독립 상품으로 우선하지 않는다.

## 도입 위험

| 업무 단계 | 확인한 현재 코드·공개 버전 경계 | 추가 개발/연동·위험 |
| --- | --- | --- |
| 승인 크레딧 목록 | 기준 `main`의 [Site 편집 구성 요소](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-site/README.md)와 [dataset 명령](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-site/src/data-commands.ts)은 행·셀 기반 초안과 재사용을 지원한다. | 참여자 권리·법적 이름·승인 증빙·DDEX 필드 매핑 원장이 아니다. 레이블의 기밀 계약이나 개인정보를 공개 연구에 넣지 않는다. |
| 라이너 노트·사본 | [Word](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-word/README.md)는 편집 UI 구성 요소다. [Workspace](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-workspace/README.md)는 브라우저 로컬 문서 목록이다. | 사본 작성은 가능 후보이나 유통사 권한, 팀 승인, 클라우드 보존, 자동 전송, 스토어 표시 검사는 확인되지 않았다. 저장·자산·배포·접근 제어는 호스트 몫이다. |
| 실제 전달·검증 | 유통사·스토어 API, DDEX 송수신, 크레딧 조회·차이 검사는 현 코드의 확인된 기능이 아니다. [#294](https://github.com/barocss/barocss-editor/issues/294)는 SDK 도입 추적이며 음악 연동의 승인 근거가 아니다. | 계약/권한·필드 정합성·스토어별 표시 범위·전파 지연·예외 처리·지원 부담이 크다. [#291](https://github.com/barocss/barocss-editor/issues/291) 사본 출처 추적, [#337](https://github.com/barocss/barocss-editor/issues/337) 수동 인계 기록은 계획/추적이며 완성 기능이 아니다. |
| 상용 경계 | 공개 [MIT 라이선스](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/LICENSE)는 상용 사용을 허용한다. 2026-09-23 npm 메타데이터의 `@barocss/office-site`와 `@barocss/office-word`는 각각 **0.1.2**다. | npm 설치·실사용은 미검증이며 `main` 기능과 동일하다고 보지 않는다. 호스팅, 접근권한, 백업, 유통사 연동, 스토어 QA, 온보딩·지원 원가는 별도다. |

**도입 경로 제안 — 미실행.** PM이 이용 허가를 받은 **과거 크레딧 정정 한 건**과 레이블의 기존 절차를 확보한다. 담당자가 증빙된 이름·역할, 유통사 허용 여부, 제출·수신 시점, 적용 대상으로 사전 지정한 스토어의 실제 표시/미표시/불가 사유를 같은 종료 기준으로 기록한다. 먼저 유통사 대시보드+표/체크리스트와 비교한다. Wonffice 구성 요소를 쓰더라도 초안/대조에 한정하고 실제 계정 수정은 이번 연구가 수행하지 않는다. 유통사가 수정하지 못하거나 스토어가 표시하지 않으면 **막힌 항목**으로 남긴다.

**출시 시점 영향.** Spotify 수신 뒤 통상 7일, DistroKid 수락 서비스 1~2주, TuneCore는 주요 스토어 약 2주이나 다른 곳은 수주~수개월 또는 미반영 가능하다는 각 공급자 안내를 2026-09-23 확인했다. 영향은 발매·홍보 마감 전 표시 확인 약속을 할 수 없다는 점이다. 실제 고객 일정은 **미확인**이다. PM은 과제 설계 직전과 고객의 실제 배포/홍보 일정 확인 때 유통사별 수정 규칙·스토어 반영 안내를 재확인해야 한다. CD Baby의 금지 항목과 가격도 같은 시점에 재확인한다.

## 미검증 가설·과금

- **사용 가치:** 한 레이블에서 크레딧 승인본과 실제 표시를 대조하는 반복 노동·오류 복구 비용이 표/유통사 UI의 비용보다 크다. 정정 빈도·시간·오류 건수 **미확인**이다. 단일 유통사 화면과 체크리스트로 충분하면 기각한다.
- **구매:** 레이블 예산 책임자가 내부 대조·지원에 요금을 승인한다. 참여 레이블·구매 권한·제안 반응·결제 **미확인**이다. 공급자 요금과 크레딧의 직업상 중요성을 지불 의사로 바꾸지 않는다.
- **과금 후보:** 반복 정정이 증명되면 레이블 팀의 검증/지원 이용료 또는 과제별 도입 지원. 가격은 정하지 않는다. 공개 MIT 편집기 자체를 독점 상품으로 가정하지 않는다. [#296](https://github.com/barocss/barocss-editor/issues/296)에서 실제 구매자·지원 원가를 본 뒤 결정한다.
- **비용·손익 민감도:** `기존 총비용 = 증빙 수집 + 유통사 입력/문의 + 스토어 확인 + 예외 해결 + 기존 도구 비용`; `후보 총비용 = 이관/재입력 + 승인·권한 확인 + 유통사 연동/수동 인계 + 스토어 QA + 호스팅/백업 + 교육/지원 + 요금`; `순편익 = 기존 총비용 − 후보 총비용`. 정정 건수, 역할 수, 유통사/스토어 수, 표시 지연, 막힌 항목, 지원 시간을 변수로 둔다. 현재 손익분기점·시장 규모·매출은 계산할 자료가 없다. 유통사 정책으로 완료할 수 없는 항목은 절감 성과에 넣지 않는다.

**중단 조건.** 유통사 자체 화면이 같은 정확도로 더 싸게 끝내거나, 스토어 표시를 확인할 권한·수단이 없거나, 승인 근거·권리 정보를 다룰 보안·지원 비용이 절감액을 넘거나, 수정 불가 항목이 주된 요구라면 보류한다. 새 연동·권한·원장 기능은 Product Master PM에게 **범위 변경 제안**으로만 전달한다. 조사로 구현·가격·출시를 승인하지 않는다.

## 성과 측정 제안

[측정 계약](Measurement-Contract), [#289](https://github.com/barocss/barocss-editor/issues/289), [#294](https://github.com/barocss/barocss-editor/issues/294), [#297](https://github.com/barocss/barocss-editor/issues/297)를 재사용한다. 대상·관찰 기간과 합격 기준은 실제 과제 전에 PM이 고정한다. 분모 0은 0%가 아니라 **미확인**이다. 편집기 저장 클릭을 스토어 반영으로 세지 않는다.

| 지표 | 대상·기간·분자/분모 | 자료 출처·담당 역할 제안 |
| --- | --- | --- |
| 승인 크레딧 표시 일치 | 첫 동의 받은 과거 정정 과제의 사전 등록 **수정 가능·표시 지원** 스토어/필드 중 승인된 이름·역할과 일치해 실제 확인한 항목 / 해당 적격 항목 전체. 불가·미표시는 별도 건수 | 레이블 승인본, 유통사 제출 기록, 스토어 확인 시각/화면. 레이블 담당자·QA·PMF. 현재 분모 0 |
| 독립 업무 완료·시간 | 같은 첫 과제에서 도움 없이 승인 근거→허용 여부→제출/인계→최종 확인·예외 기록까지 끝낸 적격 과제 / 시작한 적격 과제. 기존 UI+표와 동일 종료 기준의 총시간 비교 | 동의받은 관찰·지원 기록. UX·QA·PMF. 현재 분모 0 |
| 사용 약속→실행·반복 | 사전 합의 기간에 실제 정정 업무를 수행한 레이블 / 과제에 동의한 적격 레이블. 다음 **실제 정정 과제**가 생겼을 때 다시 사용한 초기 활성 레이블 / 그 과제가 생긴 초기 활성 레이블 | 승인된 작업 기록. PM·PMF. 발생하지 않은 과제는 분모에서 빼고 수를 공개. 현재 분모 0 |
| 제안→결제·유지 | 같은 조건 제안 뒤 실제 결제를 확인한 적격 구매자 / 제안받은 적격 구매자. 갱신 시점 도래 유료 레이블 중 갱신 / 갱신 대상 레이블. 기간은 제안 전 고정 | 제안·결제·환불·갱신 집계. Growth·PM·Operator. 현재 분모 0, 실제 배정 미확인 |
| 건당 지원·운영 원가 | 적격 정정 한 건의 이관·QA·호스팅·연동·예외/문의 시간과 비용. 기존 방식과 같은 범위 비교 | 지원 티켓, 시간, 공급자 청구. Support·Operator·PMF. 현재 자료 없음 |

출시 후 같은 버전·집단·기간의 실제 사용·전환·유지 증거가 나오면 위 가설과 비교해 유지·수정·보류 이유를 남긴다. 지금은 그 자료가 없다.

## 상태·PM 인계

| 상태 | 확인 결과·남은 위험 | 다음 담당 역할과 실제 배정 |
| --- | --- | --- |
| 준비 완료 | 유통사·스토어의 수정 가능 범위·지연과 공개 대안, `main`/npm의 기능 경계 및 중단 조건 조사 | Product Master PM이 후보 우선순위 검토. 이는 연구 상태다 |
| 미완료 | 실제 레이블 한 건의 승인→유통사 제출→지원 스토어 표시 대조와 기존 방식 비용 비교 | PM이 고객 접근을 정한 뒤 레이블 담당자·UX·QA·Support 범위를 배정 |
| 미확인 | 참여 레이블·예산 구매자·사용/지불 의사·정정 빈도·실제 고객 일정·증거 취급·담당자의 실제 배정. 인터뷰·관찰·유료 실험·외부 계정 실행 각 0건 | PM이 [#289](https://github.com/barocss/barocss-editor/issues/289)에서 참여자·증거 확보 담당과 배정 근거를 확인. 조직 전체의 담당 부재로 단정하지 않음 |
| 해당 없음 | 이번 조사에서 유통사 수정 대행, 구현·계약·결제, 가격·출시 확정 | 기술 추적 [#322](https://github.com/barocss/barocss-editor/issues/322), 사업 판단 #296 |

새 이슈나 출시 필수 조건은 추가하지 않는다. 다음 질문 후보: **MR-25 — 소규모 전자상거래 브랜드의 제품 설명·관리 안내 변경을 판매 채널과 동봉 안내문에 일치시키는 데 구매 이유가 있는가?** [MR-17](Market-Research-2026-09-23-17)의 매물 정보, [MR-18](Market-Research-2026-09-23-18)의 메뉴 정보와 겹치는지 먼저 확인한다.

출처·실패 메모: 위 외부 자료는 모두 2026-09-23에 확인했다. 가격은 영어/USD 공개 안내이고 실제 레이블 지역·세금·계약은 미확인이다. 최초 DDEX Release Delivery 페이지 열람은 시간 초과였고, 링크한 DDEX KB의 roles와 RIN FAQ로 범위를 제한했다. npm은 메타데이터 버전만 조회했고 tarball 실행 증거가 아니다. 유통사 계정·Spotify 실제 크레딧은 열람·수정하지 않았다. 고객의 사용·지불 의사 자료를 찾거나 만들지 않았다.

게시 인계: [시장 연구 추적 이슈 댓글](https://github.com/barocss/barocss-editor/issues/326#issuecomment-5789210569), [제품 방향 Discussion 댓글](https://github.com/barocss/barocss-editor/discussions/287#discussioncomment-18561850). 두 게시의 작성 계정 `easylogic`을 확인했다. 회차 문서 작성·인계 확인: **2026-09-23T04:46:31Z**. 최종 Wiki 게시 commit과 완료 UTC는 로컬 운영 상태에 기록한다.
