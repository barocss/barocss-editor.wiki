# MR-18 — 메뉴 가격 변경 뒤 온라인 메뉴와 인쇄 파일의 일치

- 질문: 음식점 메뉴 가격 변경 때 온라인 메뉴와 인쇄용 파일의 불일치가 Wonffice의 별도 구매 이유가 되는가?
- 범위: 미국 음식점의 메뉴 품목 가격 한 건을 바꾼 뒤 주문용 온라인 메뉴와 매장 인쇄 파일을 확인하는 업무. 사용자는 매장 관리자·메뉴 제작 담당, 구매자는 매장 소유주 또는 운영 책임자라는 **가설**이다. 실제 고객·역할 배정은 확인하지 않았다. 한국 영업·법적 표시 요건은 이번 범위 밖이다.
- 기준: 원격 `main` `94a9496826d0ea5b1cd06714ff4da45aef7ec8af`; 공식 자료 확인일 2026-09-23 UTC. 고객 인터뷰·업무 관찰·유료 실험·외부 계정 실행은 각각 0건이다.
- 판단: **메뉴 동기화 전용 상품을 첫 고객 검증 후보로 올리지 않는다.** Square가 POS·온라인 주문·키오스크 등 고객 채널의 메뉴를 관리하고, MustHaveMenus가 Toast/Square 원본에서 웹·인쇄 메뉴를 만드는 대안을 제공한다. 이미 인쇄한 종이의 교체는 어떤 파일 동기화만으로 끝나지 않는다. 지금 Wonffice Site/Word에는 POS 가격 원장·채널별 공개·인쇄물 교체 확인이 검증되지 않았다.

## 고객·시장 근거

| 단계 | 확인 사실 또는 공급자 주장 | 추론·모르는 내용 |
| --- | --- | --- |
| 반복 업무 | 미국 [Square 메뉴 도움말](https://squareup.com/help/us/en/article/6424-create-menus-with-square-for-restaurants)은 메뉴 품목의 이름·가격·설명 일괄 수정과 POS·온라인 주문·키오스크·배달 앱 채널 지정을 안내한다. [주문 프로필 도움말](https://squareup.com/help/us/en/article/8645-manage-menus-on-your-ordering-profile)은 메뉴 수준·품목 수준의 공개 설정을 모두 확인하라고 하며, 저장 후 반영에 시간이 걸릴 수 있다고 한다. | 가격 수정 뒤 각 채널과 별도 인쇄 파일을 확인할 업무는 **추론**이다. 고객의 실제 변경 빈도, 불일치·정정 비용, 인쇄 수량과 교체 방식은 모른다. |
| 현재 대안 | [Toast 파트너 페이지](https://pos.toasttab.com/partners/directory/musthavemenus)는 MustHaveMenus가 Toast 데이터로 웹·인쇄·디지털 화면을 갱신한다고 **공급자가 설명**한다. [MustHaveMenus 가격·기능](https://www.musthavemenus.com/menu/pricing.do)은 Pro의 Toast/Square 연동·웹 삽입·PDF 다운로드·인쇄 주문을 제시한다. [Canva 메뉴](https://www.canva.com/menus/)는 디자인·PDF 내보내기·인쇄 주문을 제공한다. | 외부 플랫폼의 자동 반영 지연, 인쇄 재주문 절차, 메뉴 내용의 실제 일치율은 계정 실행 없이 검증하지 않았다. Square+기존 메뉴 제작기/인쇄 업체가 기본 대안이다. |
| 재사용 가능한 현재 코드 | [Site README](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-site/README.md)는 편집·재사용 콘텐츠·내보내기 보조와 호스트의 저장·게시·권한 책임을 설명한다. [Site 앱](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/apps/site/src/app.tsx#L824)은 HTML·ZIP 다운로드를 호출한다. [Word README](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-word/README.md)는 문서 편집·레이아웃을 설명하고 [Word 앱 인쇄](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/apps/word/src/app.tsx#L258)는 `window.print()`다. [Workspace](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-workspace/README.md)는 브라우저 로컬 저장이다. | 메뉴 데이터·POS 연결·웹 호스팅·인쇄 주문·이미 놓인 종이 교체·최종 가격 일치 검사는 **현재 검증 기능으로 세지 않는다**. Site HTML·Word 인쇄 호출만으로 두 채널의 가격 일치를 주장할 수 없다. |
| 공개 버전·라이선스 | npm registry의 `@barocss/office-site`와 `@barocss/office-word` 메타데이터는 각각 `0.1.2`다(2026-09-23 조회). 저장소의 [MIT 라이선스](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/LICENSE)를 확인했다. | npm tarball 설치·실행이나 `main`과의 동일성은 **미확인**이다. 공개 라이선스의 사용 허용과 호스팅·POS 연동·지원·인쇄/재인쇄 비용은 별개다. |

## 도입 위험과 비용·손익 민감도

도입 경로 가설은 기존 POS를 가격 원장으로 유지하고, 실제 가격 변경 한 건에서 온라인 주문 화면과 새 인쇄 파일·매장 내 기존 종이의 가격을 수동으로 대조하는 것이다. 이는 연구 설계이며 제품 기능·외부 게시·인쇄 주문의 승인이나 실행이 아니다. Square 메뉴는 위치·판매 채널·품목 수준 설정이 달라, 메뉴 저장만으로 모든 고객 화면이 같다고 가정하면 안 된다. 인쇄 파일이 맞아도 이미 고객에게 배포한 종이는 별도 회수·교체가 필요하다. 사진·디자인 자산 사용권, 품목 정보·세금·지역별 표시와 인쇄 품질은 실제 도입 전에 담당자가 확인해야 하며 이번 조사에서 법적 적합성을 판정하지 않았다.

미국 [MustHaveMenus 공개 가격](https://www.musthavemenus.com/menu/pricing.do)은 Design **USD 24/월(연 청구)**, POS 연동이 포함된 Pro **USD 50/매장/월(연 청구)**를 표시한다. 같은 페이지 FAQ는 Pro **USD 59/월(월 청구) 또는 USD 600/년(연 청구)**라고 한다. `50 × 12 = 600`으로 연 청구 수치는 일치한다. Design은 POS 연동 가격으로 취급하지 않는다. 인쇄 주문·배송·Toast/Square 원계약·세금의 적용 비용은 별도 확인 대상이다. 공개 가격과 공급자 후기·사례는 고객의 실제 지불 의사나 Wonffice 매출 증거가 아니다.

순편익 가설: `가격 변경 건수 × (기존 방식의 수정·채널 대조·인쇄 교체 시간 − 시험 방식의 같은 시간) × 담당 시간당 비용 + 실제 확인된 정정/재인쇄 손실 감소 − (도구 요금 + POS 연동·호스팅·교육·지원·인쇄/배송 비용)`. 고객 입력값은 모두 미확인이고 계산에 임의 값을 넣지 않았다. 기존 MustHaveMenus Pro가 충분하면 추가 제품의 편익이 0 이하일 수 있다.

| 출시 시점 변수 | 출처·확인일 | 영향 / 상태 / 재확인 |
| --- | --- | --- |
| Square 메뉴·채널 설정과 주문 프로필 반영 | [메뉴](https://squareup.com/help/us/en/article/6424-create-menus-with-square-for-restaurants), [주문 프로필](https://squareup.com/help/us/en/article/8645-manage-menus-on-your-ordering-profile), 2026-09-23 | 온라인 최신본 확인 절차에 영향. 실제 계정 적용 **미확인**. 후보 시험 전 재확인. |
| MustHaveMenus POS 연동·가격·인쇄 경로 | [Toast 파트너](https://pos.toasttab.com/partners/directory/musthavemenus), [요금](https://www.musthavemenus.com/menu/pricing.do), 2026-09-23 | 경쟁 기능·총원가에 영향. 실제 계약·인쇄 비용 **미확인**. 후보 시험 전 재확인. |
| 고객의 메뉴 변경·재인쇄·계약 갱신 일정 | 고객 자료 없음, 2026-09-23 | 출시 시점 영향 **미확인**. PM이 참여자 확보 시 확인; 날짜를 만들지 않음. |

## 미검증 가설과 검증·중단 조건

- **사용 가설:** 접근 가능한 매장이 최근 가격 변경 한 건의 POS 원본, 온라인 주문 화면, 새 인쇄 파일, 매장 내 종이 교체 기록을 자료 취급 허용 범위에서 제시할 수 있다면 같은 종료 조건으로 기존 방식과 시험 방식을 비교한다. 실제 매장·구매자·참여 의사는 미확인이다.
- **지불 가설:** 권한 있는 구매자가 실제 도입·지원·인쇄 비용을 포함한 명시 조건 제안을 받고 승인된 유료 시험·실제 결제로 이어져야 한다. 무료 사용·관심·공개 요금은 유료 전환이 아니다.
- **반증/중단:** Square+MustHaveMenus/Canva/인쇄 업체가 필요한 최신본을 더 적은 비용으로 제공하거나, 시험 방식의 재입력·재인쇄·지원 비용이 더 크면 별도 상품 가설을 보류한다. 매장에 인쇄 메뉴가 없거나 회수/교체를 확인할 수 없다면 이 질문의 대상에서 제외한다.
- **인계:** [#289](https://github.com/barocss/barocss-editor/issues/289)에서 참여 가능한 음식점, 최근 변경 기록, 구매자·승인자, 자료 취급·증거 확보 담당과 실제 배정 근거를 PM이 정한다. 이번 조회에서는 배정을 확인하지 못했다. [#294](https://github.com/barocss/barocss-editor/issues/294) SDK 도입, [#296](https://github.com/barocss/barocss-editor/issues/296) 수익/원가, [#297](https://github.com/barocss/barocss-editor/issues/297) 측정, [#322](https://github.com/barocss/barocss-editor/issues/322) 기술 출시 추적을 재사용한다. 새 기능·출시 필수 조건은 자동 추가하지 않는다.

## 성과 측정 제안

[Measurement-Contract](Measurement-Contract)의 `task_attempt`와 저장·재열기·실제 외부 결과 구분을 따른다. 아래는 PM의 기간·담당·합격 기준 결정 전 초안이다. 본문·가격표·고객 식별 자료는 공개 Wiki에 남기지 않는다.

| 지표 | 대상 집단·기간 | 분자 / 분모 | 자료 출처·담당 |
| --- | --- | --- | --- |
| 변경 건 독립 완료 | 동의한 적격 매장의 실제 가격 변경 건; 시험 전 정한 관찰 기간 | POS 원본, 온라인 주문 화면, 새 인쇄 파일, 기존 종이 교체까지 도움 없이 확인한 건 / 시작한 적격 변경 건 | 최소화한 관찰 체크표·승인된 화면 확인. PM 범위 결정, 연구 담당 관찰, QA 종료 판정 검토. 도움·검사 불가 별도. |
| 가격 불일치·정정 | 같은 변경 건의 사전 지정 품목·표면 | 틀린 가격 항목 수 / 확인 대상 가격 항목 수; 정정 건 / 완료 건 | 승인된 대조표·정정 기록. 연구 담당 집계, QA 검토. 검사 불가 항목은 0으로 채우지 않음. |
| 첫 가치 도달 시간 | 기존 방식과 시험 방식의 동일 가격 변경 건 | 변경 시작부터 올바른 온라인 결과와 인쇄 교체 확인까지 경과 시간 | 관찰 시각·매장 교체 기록. 연구 담당; 미완료는 성공 시간 평균에서 분리. |
| 제안→유료 전환 | 같은 조건의 제안을 받은 적격 구매자; PM이 정한 제안 후 기간 | 실제 결제 확인 고객 / 조건 제안을 받은 적격 고객 | 승인된 제안·결제 기록. PM이 실제 자료 담당 배정. 현재 분모 0으로 **미확인**. |
| 반복·유료 유지 | 초기 독립 완료 매장의 다음 실제 가격 변경 주기; 계약 갱신 도래 시 | 새 변경을 완료한 매장 / 후속 관찰 시점 도래 매장; 갱신 확인 고객 / 갱신 도래 유료 고객 | 최소화한 업무·결제 기록. PM이 주기와 담당 결정, PMF 가설 비교. 로그인·같은 시험 반복 제외. |
| 운영 손익 | 시험 또는 출시 후 매장별 관찰 기간 | 지원·재입력·재인쇄·복구 시간과 비용 / 적격 변경 건 또는 유료 매장 | 운영·지원 기록. PM이 운영 담당 지정. 누락 비용은 0으로 대체하지 않음. |

현재 확인 범위는 공식 공급자 문서, 원격 `main`, 공개 npm 버전 메타데이터, 기존 Wiki·이슈·Discussion이다. 출시 후 고객 사용·전환·유지 자료는 확보하지 못했다. 실제 근거가 생기면 이 회차의 “인쇄 파일·현장 교체가 잔여 업무” 가설과 같은 집단·버전·기간의 결과를 비교하고 유지·수정·보류 이유를 기록한다.

## 상태와 다음 질문

| 대상 | 상태 | 다음 담당 |
| --- | --- | --- |
| 공식 대안·코드 경계·요금/비용·중단 조건 조사 | 준비 완료 | Product Master PM이 후보 순서 판단 |
| 실제 매장 변경 건의 웹·파일·종이 교체와 지원 원가 비교 | 미완료 | PM이 #289 참여자·자료 담당 지정 후 PMF/QA 협의 |
| 고객·구매자·반복 문제·사용/지불 의사·고객 일정·실제 배정 | 미확인 | Product Master PM |
| POS/인쇄 연동 개발, 계약·가격·출시 결정, 제품 전체 준비 판정 | 해당 없음 | Product Master PM이 별도 범위 판단 |

새 이슈·출시 필수 조건은 추가하지 않는다. 다음 후보: **MR-19 — 다국어 관광 안내의 변경·승인·웹/인쇄 납품에서 별도 구매 이유가 있는가?** 고객 접근 근거를 먼저 확인하며 첫 alpha 범위로 자동 추가하지 않는다.

완료 시각(UTC): `2026-09-23T03:04:50Z`. [시장 연구 #326](https://github.com/barocss/barocss-editor/issues/326)과 [고객군 Discussion #287](https://github.com/barocss/barocss-editor/discussions/287)에서 이어간다.
