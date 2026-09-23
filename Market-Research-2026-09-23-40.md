# MR-40 — iOS 앱 출시 뒤 업데이트 설명 오류와 자체 안내 검수

확인일: **2026-09-23 UTC**. 질문: **미국 영어권의 소규모 디지털 읽기 서비스가 iOS 앱의 기발행 버전 ‘What’s New’에 잘못된 기능 설명을 발견했을 때, App Store와 자체 안내 페이지의 정정·대조 업무에 별도 구매 이유가 있는가?** 범위는 이미 미국 App Store에 공개된 **한 iOS 버전의 영어 업데이트 설명 한 항목**이다. 앱 코드 수정·빌드 배포·스크린 설계는 범위 밖이다. 기준 원격 `main` `0ffcd77f535c4e4cd080cef65c0178c2cfbd9c78`. 직전 `41df1b8`에서 이 commit까지 Note·Site·Workspace·LICENSE의 관련 경로에는 diff가 없다. 새 인증/백엔드 변경을 App Store 연동 기능으로 세지 않는다. 고객 인터뷰·업무 관찰·유료 실험·App Store Connect 계정 실행은 각 **0건**이다.

**질문 변경 사유:** 최초 후보인 Steam 기발행 공지 본문/자체 웹 대조는 [MR-08](Market-Research-2026-09-20-08)의 게임 변경 안내·Steam 게시 조건과 중복된다. [MR-36](Market-Research-2026-09-23-36)은 Steam 언어 주장/빌드를 다룬다. 이번에는 **출시된 iOS 버전에 묶인 업데이트 문구**와 수정 가능한 별도 안내의 차이를 묻는다. [MR-27](Market-Research-2026-09-23-27)의 API 사용 중단 문서, [MR-38](Market-Research-2026-09-23-38)의 Apple News 기사 제목과도 배포·수정 권한이 다르다.

**판단 제안:** App Store Connect와 기존 자체 도움말/CMS·체크리스트가 기본 대안이다. 이미 공개된 ‘What’s New’를 Wonffice가 직접 고치거나 수정 속도를 높인다는 주장은 하지 않는다. **별도 업데이트 문구 편집·배포 유료 상품은 보류**한다. 실제 팀이 버전별 승인 설명, 수정 가능한 프로모션 문구, 자체 안내와 고객에게 보이는 Store 내용을 반복 대조하고 그 비용을 줄일 때에만 비민감 검수 기록을 조건부 후보로 둔다. 조사 결과를 첫 alpha 필수 조건·가격·출시 약속으로 바꾸지 않는다.

## 1. 고객·시장 근거

| 단계 | 확인 사실·공급자 주장 / 추론·가정 |
| --- | --- |
| 시장·사용자·구매자 | **가정:** 미국 App Store에 이미 앱을 운영하는 소규모 디지털 읽기 서비스. 콘텐츠/릴리스 담당자가 승인 설명을 관리하고, App Store Connect 권한자가 Store 문구를 다루며, 제품 운영 예산 책임자가 검수 비용을 승인한다. 실제 고객, 역할 분리, 앱 버전 주기, 구매권자·예산은 **미확인**이다. |
| 반복 업무 | **가설:** 공개 문구 오류 접수→실제 버전의 기능/고객 영향 확인→승인된 정정 문구·대상 버전 결정→자체 안내 수정→App Store에서 수정 가능한 표면과 불가능/미확인 표면 구분→미국 Store 표시와 지원 답변 대조→예외 기록. 잘못된 ‘What’s New’를 곧바로 덮어쓸 수 있다고 전제하지 않는다. |
| 버전 문구의 기존 경로 | [Apple의 버전 정보](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information)는 ‘What’s New in this Version’을 새 기능·수정 사항 설명, 최대 **4,000자**, 첫 버전을 제외한 후속 버전의 필수 현지화 가능 항목이라고 설명한다. [편집 가능 속성 표](https://developer.apple.com/help/app-store-connect/reference/app-information/required-localizable-and-editable-properties)는 이 항목을 **새 버전 제출 없이 언제든 편집 가능**으로 표시하지 않는다. 이는 공급자 규칙이며 실제 고객 계정 재현이 아니다. |
| 사후 수정의 경계 | [Apple App Store Connect API 버전 현지화 안내](https://developer.apple.com/documentation/appstoreconnectapi/app-store-version-localizations)는 프로모션 텍스트는 언제든 바꿀 수 있으나 다른 속성은 앱 상태가 편집 가능할 때 수정한다고 설명한다. [앱 상태 안내](https://developer.apple.com/help/app-store-connect/reference/app-information/app-and-submission-statuses)는 `Ready for Distribution`을 수락된 공개 준비 상태로 두고, 메타데이터 편집 가능 상태를 따로 나타낸다. **추론:** 이미 공개된 버전의 What’s New를 프로모션 텍스트 수정과 같게 취급할 수 없다. 계정별 실제 버튼·API 응답은 미확인이다. |
| 수정 가능한 안내·대안 | [Apple의 제품 페이지 안내](https://developer.apple.com/app-store/product-page/)는 최대 **170자**의 프로모션 텍스트를 새 버전 제출 없이 언제든 바꿀 수 있다고 한다. 설명 본문은 새 버전 제출 시 수정한다고 설명한다. 자체 도움말/CMS와 스프레드시트 체크리스트도 대안이나 해당 고객의 존재·호스팅·권한은 미확인이다. 프로모션 텍스트는 과거 버전 What’s New의 동일한 위치/역할이 아니다. |
| 새 버전 경로 | [Apple 새 버전 생성 절차](https://developer.apple.com/help/app-store-connect/update-your-app/create-a-new-version)는 새 버전 번호·메타데이터·빌드 업로드·App Review 제출을 요구한다. 이것은 출시된 설명 한 줄의 즉시 덮어쓰기와 같지 않다. 실제 고객이 새 버전까지 낼지, 지원 페이지로 우선 알릴지는 고객 판단이다. |

출처는 모두 **Apple 공식 글로벌/미국 영어 문서**, 확인일 **2026-09-23 UTC**다. 미국 시장을 연구 대상으로 좁혔으나 해당 고객의 Store 국가·현지화·버전 상태는 실행하지 않아 **미확인**이다. [Apple Developer Program 등록 안내](https://developer.apple.com/programs/enroll/)는 일반 멤버십 **USD 99/년**, 지역별 현지 통화·가격 차이와 일부 기관 면제 가능성을 안내한다. 이번 후보는 이미 등록된 앱 팀을 가정한다. 이 Apple 공급자 비용은 Wonffice 가격, 고객 추가 지불 의사, 우리 매출 증거가 아니다. App Store 앱 매출이나 구독료도 우리 수익으로 전환하지 않는다. 공식 문서의 속성 표와 API 안내는 서로 보완한다. 실제 계정 상태가 달라지면 차이를 기록하고 편집 가능 여부를 판정 보류한다.

## 2. 도입 위험·실제 기능

**현재 코드:** 기준 `main`의 [Note→Site 변환](https://github.com/barocss/barocss-editor/blob/0ffcd77f535c4e4cd080cef65c0178c2cfbd9c78/packages/office-workspace/src/workspace.ts#L139)은 Note에서 Site로 **사본**을 만든다. [Site HTML 내보내기](https://github.com/barocss/barocss-editor/blob/0ffcd77f535c4e4cd080cef65c0178c2cfbd9c78/packages/office-site/src/export-html.ts#L224)는 자체 안내 페이지의 HTML 산출 후보이다. 현재 코드에서 App Store Connect 권한·버전 상태 조회·메타데이터 제출, 자체 사이트 호스팅·공개 URL 반영, Store 공개면 확인을 재사용 기능으로 확인하지 못했다. `apps/`, `packages/`, `docs/`의 `App Store Connect`, `What's New`, `promotional text` 검색 결과는 관련 구현을 보여주지 않았다. 외부 호스트 연동 전체의 부재를 단정하지 않는다. [#291](https://github.com/barocss/barocss-editor/issues/291) 원본 사본 추적과 [#337](https://github.com/barocss/barocss-editor/issues/337) 수동 인계 기록은 계획/제안이며 현재 App Store 동기화가 아니다.

**공개 버전:** 기준 `main`의 Note·Site `package.json` 선언과 2026-09-23 UTC 조회한 npm 공개 `@barocss/office-note`, `@barocss/office-site` 메타데이터는 각 **0.1.2 / MIT**다. npm tarball 설치·동작 일치는 시험하지 않았다. [MIT 라이선스](https://github.com/barocss/barocss-editor/blob/0ffcd77f535c4e4cd080cef65c0178c2cfbd9c78/LICENSE)는 상용 사용을 허용한다. 공개 편집기 자체가 독점 과금 근거는 아니다. 검수 기록을 운영하려면 인증, 승인본 보존, 자체 사이트 배포·백업, App Store 상태 재확인, 지원·온보딩 비용이 더 든다.

| 외부 조건·출처/확인일 | 출시 영향·상태 | 재확인 시점·다음 담당 역할 |
| --- | --- | --- |
| What’s New는 버전별 문구이며 언제든 편집 가능 항목이 아님 / [속성 표](https://developer.apple.com/help/app-store-connect/reference/app-information/required-localizable-and-editable-properties), 2026-09-23 | 사후 오류를 단순 CMS 저장으로 고쳤다고 약속할 수 없다. 공식 규칙 **준비 완료**, 고객 계정/상태 **미확인** | 과제 채택 직전·앱 버전 상태 변경 때 / 고객 App Store 권한자·PM |
| 프로모션 텍스트는 170자·언제든 변경 가능 / [제품 페이지](https://developer.apple.com/app-store/product-page/), 2026-09-23 | 임시 안내 후보이지만 과거 What’s New 자체 정정은 아니다. 실제 표시·승인 책임 **미확인** | 고객 정정 결정을 할 때와 공개 확인 직전 / 릴리스 담당·QA |
| 새 버전은 빌드/심사 경로 / [새 버전](https://developer.apple.com/help/app-store-connect/update-your-app/create-a-new-version), 2026-09-23 | 다음 앱 버전까지 수정이 지연될 수 있다. 고객 일정·심사 결과 **미확인** | 실제 릴리스 계획이 잡힐 때 / Product Master PM·릴리스 담당 |
| Store 정보 반영은 조건에 따라 지연 / [앱 정보 편집](https://developer.apple.com/help/app-store-connect/create-an-app-record/view-and-edit-app-information), 2026-09-23 | Apple은 정보 변경이 일부 국가/지역에 보이기까지 최대 24시간 걸릴 수 있다고 설명한다. **수정 가능 속성에 한정해 해석**하며 What’s New의 수정 SLA로 쓰지 않는다 | 실제 수정 직전과 사전 정한 확인 시각 / QA |
| 고객 발매·홍보·지원 일정 | 자료 없음. **미확인** | PM이 실제 고객 참여·권한 확보 후 확인. 임의 날짜를 만들지 않음 |

**도입 경로 제안(미실행):** PM이 동의받은 적격 앱 운영팀의 비민감 과거 업데이트 설명 오류 한 건 또는 합성 시나리오를 확보한다. 사전에 실제 앱 버전, 승인된 올바른 기능 주장, App Store What’s New/프로모션 텍스트/실재하는 자체 안내 URL의 검사 위치, 종료 조건을 고정한다. App Store Connect+기존 CMS/표로 처리한 총시간·오판과 후보 검수 기록을 비교한다. 실제 앱 메타데이터 변경·빌드·심사·고객 연락은 하지 않는다. 고객 개인 자료·계정 키·미출시 기능 정보는 공개 기록에 싣지 않는다.

## 3. 미검증 가설·과금·손익

- **사용 가치 가설:** 기발행 버전의 잘못된 설명을 발견했을 때 팀이 수정 가능한 표면과 불가능한 표면을 혼동하여 지원·재확인 비용이 반복된다. 실제 오류 빈도, 손실, 담당자 이동, 대안 비용은 **미확인**이다.
- **구매 가설:** 제품 운영 예산 책임자가 버전별 승인/표시 검수와 지원에 요금을 승인한다. 구매 권한·조건이 명시된 제안 반응·결제·갱신은 **미확인**이다. Apple 멤버십 가격이나 앱 매출은 고객의 Wonffice 지불 의사가 아니다.
- **과금 후보:** 실제 반복 과제에서 증분 가치가 보일 때 팀 검수/운영 지원료 또는 도입 지원비. 가격·계약을 정하지 않는다. [#296](https://github.com/barocss/barocss-editor/issues/296)의 원가·구매 증거 후 PM이 판단한다.
- **비용 민감도:** `기존 총비용 = 기능 사실 승인 + App Store 상태/편집 확인 + 자체 안내 수정 + 공개 표면 대조 + 지원·복구 + 기존 도구비`; `후보 총비용 = 승인 자료 이관 + 검수 기록/재입력 + App Store/자체 웹 수동 확인 + 호스팅/권한/백업 + 교육·지원 + 후보 요금`; `순편익 = 기존 총비용 − 후보 총비용`. 정정 횟수, 현지화 수, 대상 버전 수, 공개 표면 수, 검수 불가·심사 지연, 지원 시간을 변수로 둔다. 한 정정 회차의 총시간을 이미 센 뒤 언어·표면 수를 다시 곱하지 않는다. 입력 관측값이 없어 손익분기점·시장 규모·우리 매출을 계산하지 않는다. **공급자 손익**은 `실제 수취액 − 호스팅/보관/지원/결제/영업·개발 원가`로 별도 확인한다.
- **중단 조건:** App Store Connect+자체 CMS+표가 더 싸게 같은 정확도로 끝나거나, 버전 문구 자체 정정을 고객이 필수로 요구하는데 Apple 상태상 불가하거나, 권한·호스팅·지원 원가가 절감보다 크거나, 정정 빈도가 낮으면 보류한다. Apple API 연동/승인 원장은 PM에 **범위 변경 제안**만 한다.

## 4. 성과 측정 제안

[#289 고객 조사](https://github.com/barocss/barocss-editor/issues/289), [#294 SDK 도입](https://github.com/barocss/barocss-editor/issues/294), [#296 사업 모델](https://github.com/barocss/barocss-editor/issues/296), [#297 계측](https://github.com/barocss/barocss-editor/issues/297), [측정 계약](Measurement-Contract)을 재사용한다. 실제 과제 전에 PM이 적격 집단·기간·종료/합격 기준을 고정한다. 클릭·저장·HTML 생성은 App Store 공개 확인이 아니다.

| 지표 | 대상·기간·분자/분모 | 자료 출처·담당 역할 제안 |
| --- | --- | --- |
| 독립 정정 검수 완료 | 동의받은 적격 앱 팀의 한 과거/합성 오류 회차. 도움 없이 승인 사실→편집 가능 표면 판정→실제 공개면/예외 확인까지 끝낸 과제 / 시작한 적격 과제 | 비식별 과제표·관찰, UX/QA·PMF. 실패·중단·도움은 분모 유지 |
| 공개 주장 정확성 | 사전 고정 미국 영어 App Store 버전 문구·프로모션 텍스트·실재하는 자체 안내에서 **확인 가능한** 내용이 승인 사실/상태와 맞는 항목 / 사전 고정 적격 항목; 정정 전과 정한 재확인 시점 | 승인 사실 코드, App Store/자체 웹 공개 관측, 고객 릴리스 담당·QA. 원천적으로 수정 불가·검사 불가 별도 |
| 전체 시간·지원 원가 | 오류 접수/승인부터 공개 관측/예외 종료까지의 총 경과와 지원·교육 시간; 같은 종료 조건의 기존 방식 대비 | 동의받은 관찰·지원 기록, PMF·Support |
| 실제 사용·반복 | 합의 기간에 다음 적격 설명 정정에 실제 사용한 팀 / 그 기간 시험 사용에 동의하고 정정 기회가 온 팀; 후속 기회에 다시 쓴 초기 활성 팀 / 후속 기회가 온 초기 활성 팀 | 비식별 릴리스 업무 기록, PM·PMF. 기회 없음·무응답 별도 |
| 제안→유료 전환·유지 | 동일 조건 제안 뒤 결제 확인 구매자 / 제안받은 적격 구매자; 갱신 결제 팀 / 갱신 시점 도래 유료 팀 | 허가된 제안·결제·환불·갱신 기록, PM·사업 담당. 실제 자료/사람 배정 **미확인** |

현재 해당 자료와 분모는 없다. 0%가 아닌 **미확인**이다. 출시 후 같은 집단·빌드·기간에 실제 자료가 생기면 이전 가설과 결과·누락을 나란히 비교해 **유지·수정·보류** 이유를 기록한다.

## 상태·인계·출처

- **준비 완료:** 공식 Apple 문서, 기준 main/npm 기능 경계, 대안·비용식·중단 조건의 공개 조사. **조사 상태**다.
- **미완료:** 실제 계정 상태/스토어 표시 확인, 고객 업무·기존 방식 대비 실행 비교.
- **미확인:** 적격 앱 고객, 오류 빈도·구매권자·사용/지불 의사·실제 일정, 참여자·접근·증거 확보 담당 배정. 조회한 #289·#326 assignee는 0명이다. 조직 전체의 담당 부재라고 단정하지 않는다.
- **해당 없음:** 이 연구에서 앱 메타데이터/빌드 변경·심사·고객 연락·청구·계약·제품 구현·제품 전체 출시 승인.

**#289 후속 과제 제안(미실행):** 목적은 기존 App Store Connect+자체 CMS/표 대비 검수 기록의 증분 가치 판정. 범위는 동의한 적격 디지털 읽기 앱 팀의 비민감 과거 오류 한 건 또는 합성 과제. 완료 기준은 승인 기능 사실, 버전별 What’s New·프로모션 텍스트·자체 안내의 수정 가능/불가/미확인과 실제 미국 영어 공개 관측, 도움·재작업·지원 시간을 구분해 남기는 것. 검증은 같은 자료·종료 조건에서 기존 방식과 후보의 전체 시간·오판·복구/지원 원가 비교다. 실제 계정 수정·신규 버전 제출은 이번 범위가 아니다.

다음 **담당 역할 제안**은 Product Master PM(참여자·권한·증거 확보 담당 실제 배정, 범위 판단), PMF(가설 판정), UX/QA(관찰), 고객 릴리스 권한자(앱 버전/표시), Support(원가)다. 실제 사람 배정 근거는 확인하지 못했다. #322의 기술 출시 추적을 재사용한다. 제품 전체 출시 준비는 **미확인**이다.

**공식 출처 장부:** [Apple 버전 정보](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information), [편집 가능 속성](https://developer.apple.com/help/app-store-connect/reference/app-information/required-localizable-and-editable-properties), [App Store Connect API 버전 현지화](https://developer.apple.com/documentation/appstoreconnectapi/app-store-version-localizations), [앱·제출 상태](https://developer.apple.com/help/app-store-connect/reference/app-information/app-and-submission-statuses), [제품 페이지·프로모션 문구](https://developer.apple.com/app-store/product-page/), [새 버전 제출](https://developer.apple.com/help/app-store-connect/update-your-app/create-a-new-version), [앱 정보 반영](https://developer.apple.com/help/app-store-connect/create-an-app-record/view-and-edit-app-information), [개발자 프로그램 요금](https://developer.apple.com/programs/enroll/). 2026-09-23 UTC 확인, 미국 영어 앱 가정이며 계정·지역·비용의 실제 적용은 미검증이다. 소스·npm·MIT 근거는 위 본문 링크에 기록했다.

다음 질문 후보: **교육 서비스 운영자가 이미 응시한 온라인 강좌 퀴즈의 정답 오류를 고친 뒤 기존 응시 결과와 새 응시 화면을 어떻게 대조할 수 있으며, 별도 구매 이유가 있는가?** MR-30 강의 PDF 정정과 구분한다. 실제 고객 접근 근거가 나오면 공개 후보보다 #289 과제를 우선한다.

연구·게시 완료: **2026-09-23T09:28:38Z**. 기준 main `0ffcd77f535c4e4cd080cef65c0178c2cfbd9c78`. Wiki 본문·색인 최초 게시 커밋 `eb49c5ee9e7d27236ffc303b8c16a601a4bd472c`의 작성자·커미터는 모두 `easylogic <cyberuls@gmail.com>`이다. [#326 연구 댓글](https://github.com/barocss/barocss-editor/issues/326#issuecomment-5792355659)과 [Discussion #287 판단 댓글](https://github.com/barocss/barocss-editor/discussions/287#discussioncomment-18564728)의 작성자도 `easylogic`을 확인했다. 실제 고객 수요·유료 전환은 **미확인**이다.
