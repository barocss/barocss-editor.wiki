# MR-25 — 의류 관리 안내 정정의 웹·동봉물 대조

조사·출처 확인: **2026-09-23 UTC**. 범위: **미국 소규모 DTC 의류 브랜드가 제품 한 종류의 관리 안내를 고친 뒤 Shopify 상품 페이지와 앞으로 넣을 동봉 안내물을 확인하는 일**. 원격 `main` 기준 `94a9496826d0ea5b1cd06714ff4da45aef7ec8af`. 질문: **이 대조 업무에 별도 구매 이유가 있는가?** 브랜드가 제조·수입을 지휘하는 경우를 후보로 둔다. 단순 판매자의 법적 책임과 개별 상품의 예외는 이 조사에서 판정하지 않는다. 공개 자료·소스 조사이며 고객 인터뷰·업무 관찰·유료 실험·외부 계정 실행은 각 **0건**이다. 연구 **준비 완료**는 제품 출시 준비 완료가 아니다. [#322](https://github.com/barocss/barocss-editor/issues/322)는 기술 출시 추적이다.

[MR-17](Market-Research-2026-09-23-17)의 매물 가격/소개 파일, [MR-18](Market-Research-2026-09-23-18)의 메뉴 가격/매장 종이와 달리, 이번 질문은 **제품별 관리 안내의 근거, Shopify의 웹·인쇄 재사용 경로, 의류의 물리적 영구 라벨**을 분리한다. 웹이나 새 동봉물의 수정은 이미 판매·포장한 의류 라벨의 정정을 뜻하지 않는다.

## 고객·시장 근거

**업무·구매자 가설.** 상품/품질 담당자가 제품별 세탁·건조·주의 안내의 근거를 승인하고, 전자상거래 운영자가 Shopify 값을 바꾸며, 출고 담당자가 새 동봉물과 남아 있는 재고를 확인한다. 구매자는 브랜드 대표 또는 운영 예산 책임자일 수 있다. 실제 인원·권한·정정 빈도·오류 비용·구매자는 **미확인**이다.

| 단계 | 확인 사실·공급자 설명 (2026-09-23, 미국/영어 안내) | 추론·한계 |
| --- | --- | --- |
| 온라인 상품 정보 | [Shopify 상품 수정](https://help.shopify.com/en/manual/products/add-update-products)은 저장한 설명 등의 변경이 온라인 스토어에 즉시 적용된다고 안내한다. [Care guide metafield 자습서](https://help.shopify.com/en/manual/custom-data/metafields/using-metafields)는 제품별 안내 값을 넣고 지원 테마에 연결해 표시하는 절차를 제공한다. [일괄 metafield 편집](https://help.shopify.com/en/manual/custom-data/metafields/bulk-edit-metafields)도 있다. | 공식 제공 기능이다. 고객의 실제 테마·설정, 다중 판매 채널 반영, 과거 주문의 스냅샷은 검증하지 않았다. 웹 편집 자체는 차별점이 아니다. |
| 새 동봉 문서 | [Shopify Order Printer 템플릿](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/shopify-order-printer/creating-templates)은 기본 packing slip과 HTML/CSS/Liquid 기반 다른 동봉물 양식을 제공한다. [변수 표](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/shopify-order-printer/liquid-variables-and-filters-reference)는 Product/Variant metafield 접근을 문서화한다. [기본 packing slip](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/packing-slips)은 SKU·수량 등을 담는다. | **추론:** 같은 Shopify 관리 안내 값을 새 인쇄 템플릿에 재사용할 수 있는 경로가 있다. 제품/변형 연결, 실제 Liquid 출력·복수 품목 주문·인쇄/포장 정확성은 계정에서 시험하지 않았다. 기본 packing slip에 관리 안내가 자동으로 들어간다고 하지 않는다. |
| 물리 라벨·근거 | 미국 [FTC Care Labeling Rule 본문](https://www.ftc.gov/legal-library/browse/rules/care-labeling-textile-wearing-apparel-certain-piece-goods-text)은 적용 제조자·수입자에게 판매 전 관리 안내의 합리적 근거와, 적용 의류의 찾기 쉬운 부착 라벨 및 유용 기간 동안 참조 가능한 안내를 요구한다. [FTC 실무 안내](https://www.ftc.gov/business-guidance/resources/clothes-captioning-complying-care-labeling-rule)는 적용/예외와 포장으로 라벨이 가려질 때의 추가 표시를 설명한다. | 제품·사업자별 적용 여부는 전문가/책임자가 확인해야 한다. 웹/동봉 카드가 영구 라벨을 대신한다는 판단은 금지한다. 이미 부착된 라벨의 실제 수정·회수·재표시 비용은 이 조사에서 모른다. |
| 현재 대안·표시 가격 | Shopify 내 Care guide+테마 연결+Order Printer와 수동 인쇄·재고 확인이 직접 대안이다. [Shopify 미국 공개 가격](https://www.shopify.com/pricing)은 Basic 월 청구 **USD 39/월**, 연 청구 선택 때 **USD 29/월**을 표시한다. 국가별 기능·가격 차이를 안내한다. | 기존 스토어 구독료와 새 시험 비용은 별도다. 주문/인쇄/앱 추가 비용, 실제 요금제·세금은 미확인이다. 공급자 기능·표시 가격은 이 브랜드의 사용/지불 의사나 Wonffice 매출이 아니다. |

**판단 — 추론.** Shopify 자체가 상품별 관리 안내의 웹 표시와 Order Printer의 상품 metafield 읽기 경로를 제공하므로 **단순 웹→새 동봉물 생성 상품은 첫 alpha 우선순위에서 보류**한다. 남을 수 있는 조건부 가치는 승인 근거, SKU·생산 로트별 적용 범위, 이미 인쇄된 카드와 부착 라벨 재고의 교체/예외 기록이다. 이는 고객의 실제 비용·구매 의사가 없는 가설이다. 법적 적합성 도구를 주장하지 않는다.

## 도입 위험

| 단계 | 기준 `main`의 재사용 가능한 실제 기능 | 추가 개발/연동·장벽 |
| --- | --- | --- |
| 안내 초안·표 | [Site](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-site/README.md)는 페이지/재사용 콘텐츠·내보내기 구성 요소다. [dataset 명령](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-site/src/data-commands.ts)은 행·셀 초안을 다룬다. | Shopify 카탈로그·Care guide·SKU/로트의 승인 원장, 실제 상품 페이지 게시, Order Printer 값 연결은 확인된 기능이 아니다. 저장·자산·배포·접근 제어는 호스트 책임이다. |
| 동봉물 초안 | [Word](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-word/README.md)는 편집·레이아웃 UI 구성 요소다. | 인쇄/라벨 발주, 물리 재고 교체, 고객 주문별 맞는 카드 투입, 법적 안내 근거 확인을 제공하지 않는다. 새 파일의 정합성만으로 기존 재고는 바뀌지 않는다. |
| 배포·지원 | 공개 [MIT 라이선스](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/LICENSE)는 상용 사용을 허용한다. npm `@barocss/office-site`·`@barocss/office-word`는 2026-09-23 **0.1.2** 메타데이터를 조회했다. | tarball 설치·실행 및 `main`과의 동일성은 미검증. Shopify/프린터 연동, 호스팅·백업, 승인/권한, 품질 검수, 온보딩·지원, 재인쇄·재고 처리 비용이 남는다. [#291](https://github.com/barocss/barocss-editor/issues/291) 원본 추적과 [#337](https://github.com/barocss/barocss-editor/issues/337) 수동 인계는 계획/제안이다. |

**도입 경로 제안 — 미실행.** PM이 사용 허가를 받은 과거 제품별 관리 안내 정정 한 건을 확보한다. 기존 Shopify Care guide/테마/Order Printer 경로로 승인 근거→온라인 표시→새 동봉물 출력→출고 샘플과 구 재고·영구 라벨의 예외를 대조한다. 같은 종료 기준에서 Wonffice 초안·수동 체크를 추가했을 때 줄거나 늘어난 전체 시간·오류를 본다. FTC 적용 판단과 물리 라벨 처리는 브랜드의 책임자/전문가에게 남긴다. 상품·주문·고객 개인정보는 공개 연구로 옮기지 않는다. 합성 예시는 기술 연습일 뿐 고객 수요 증거가 아니다.

**출시 시점 요인.** Shopify의 Care guide·Order Printer 변수/템플릿·Basic 가격과 FTC 규칙을 위 공식 페이지에서 2026-09-23 확인했다. 전자는 기존 대안과 연동 비용, 후자는 정정 과제의 완료 범위에 영향을 준다. PM/기술 담당은 **실제 후보의 테마·요금제·인쇄 설정을 과제 설계 직전** 재확인한다. 법규 담당은 **제품·로트별 적용과 판매 전 절차를 실제 정정/출시 결정 직전** 재확인한다. 고객의 발매·출고·인쇄·계약 갱신 일정은 **미확인**이며 날짜를 만들지 않는다.

## 미검증 가설·과금

- **사용 가치:** 같은 관리 안내가 Shopify 웹, 새 카드, 기존 카드/라벨 재고에서 충돌해 실제 재작업이 발생한다. 충돌 건수·빈도·원가·구매자 반응은 **미확인**이다. Shopify 표준 metafield+Order Printer+체크표가 같은 정확도로 충분하면 기각한다.
- **구매 가치:** 브랜드 예산 책임자가 승인·재고 예외 대조 시간을 줄이기 위해 추가 서비스 비용을 승인한다. 실제 제안·결제는 **0건**이다. FTC 의무나 Shopify 표시 가격은 Wonffice 지불 의사가 아니다.
- **과금 후보:** 반복 과제가 확인되면 팀의 승인/지원 운영료 또는 한 번의 이관·검증 지원료를 검토할 수 있다. 법규 적합성·라벨 재작업을 자동 보장하는 요금은 제안하지 않는다. [#296](https://github.com/barocss/barocss-editor/issues/296)에서 구매자·원가 자료 뒤 판단하며 가격·계약은 정하지 않는다.
- **손익 민감도:** `기존 총비용 = 안내 근거 확인 + Shopify 편집/테마/템플릿 설정 + 웹/새 카드 QA + 구 인쇄물·라벨 재고 확인/교체 + 기존 도구/인쇄/지원비`; `후보 총비용 = 이관·이중 입력 + 승인/권한 + Shopify/프린터 연동 + 같은 QA·물리 재고 확인/교체 + 호스팅/백업 + 교육·지원 + 요금`; `순편익 = 기존 총비용 − 후보 총비용`. SKU·로트·인쇄 수량, 정정 횟수, 브랜드 자체 공장/3PL, 반품/문의, 지원 시간이 민감도다. 고객 입력값이 없어 손익분기점·시장 규모·매출은 계산하지 않는다. 온라인만 빨리 바뀌고 기존 인쇄물·라벨 교체가 그대로면 총비용이 커질 수 있다.

**반증/중단:** Shopify의 기존 metafield→인쇄 경로가 충분하거나, 대상 브랜드가 관리 안내를 거의 바꾸지 않거나, 승인 근거·로트·물리 라벨 확인 권한이 없거나, 연동·교육·재인쇄·지원 비용이 절감보다 크면 이 상품 가설을 중단한다. 신규 SKU/로트 원장·Shopify 연동은 Product Master PM에게 **범위 변경 제안**으로만 전달한다.

## 성과 측정 제안

[측정 계약](Measurement-Contract)과 [#289](https://github.com/barocss/barocss-editor/issues/289)·[#294](https://github.com/barocss/barocss-editor/issues/294)·[#297](https://github.com/barocss/barocss-editor/issues/297)를 재사용한다. 과제 전 PM이 집단·관찰 기간·합격 기준을 고정한다. 분모 0은 0%가 아닌 **미확인**이다. 편집기 저장은 실제 카드 출력·동봉이나 법규 적합성의 대리 지표가 아니다.

| 지표 | 대상·기간·분자/분모 | 자료 출처·담당 역할 제안 |
| --- | --- | --- |
| 승인 안내 일치 | 첫 동의 받은 과거 정정의 적용 SKU/로트와 사전 지정한 온라인 화면·새 카드 샘플에서 승인된 지침이 정확한 항목 / 적격 확인 항목 전체. 구 카드·라벨 재고 불일치/미처리 별도 수 | 승인 근거·SKU/로트 목록, 화면·출력 샘플·재고 확인. 브랜드 품질 담당·QA·PMF. 현재 분모 0 |
| 독립 업무 완료·시간 | 정정 근거→웹 표시→새 카드 출력→구 재고/라벨 예외 기록까지 도움 없이 끝낸 적격 과제 / 시작한 적격 과제. 기존 Shopify 방식과 동일 종료 조건의 총시간 | 동의받은 관찰·지원 기록. 운영자·UX·QA·PMF. 현재 분모 0 |
| 약속→실행·반복 사용 | 합의 기간 실제 정정을 완료한 브랜드 / 참여 동의한 적격 브랜드. 다음 **실제 정정 과제**가 생겼을 때 다시 사용한 초기 활성 브랜드 / 그 과제가 생긴 초기 활성 브랜드 | 승인된 작업 기록. PM·PMF. 과제 미발생 집단 수 별도. 현재 분모 0 |
| 제안→유료·갱신 | 동일 조건 제안 뒤 결제를 확인한 적격 구매자 / 제안을 받은 적격 구매자. 갱신 시점 도래 유료 브랜드 중 갱신 / 갱신 대상 브랜드 | 제안·결제·환불·갱신 집계. Growth·PM·Operator. 현재 분모 0, 실제 배정 미확인 |
| 건당 총비용 | 정정 한 건의 근거 확인·이관·웹/인쇄 QA·로트 확인·지원/재인쇄·호스팅/연동 비용. 기존 방식과 동일 범위 비교 | 시간 기록·지원 티켓·인쇄/공급자 청구. Support·Operator·PMF. 현재 자료 없음 |

실제 사용·전환·유지 결과가 확보되면 같은 버전·집단·기간의 위 가설과 비교해 유지·수정·보류 이유를 기록한다. 지금 결과를 추정하지 않는다.

## 상태·PM 인계

| 상태 | 확인 결과·남은 위험 | 다음 담당 역할과 실제 배정 |
| --- | --- | --- |
| 준비 완료 | Shopify의 웹 관리 안내·Order Printer 재사용 경로, 미국 FTC 물리 라벨 경계, `main`/npm 기능 범위와 비용 변수의 공개 조사 | Product Master PM이 우선순위 검토. 이는 연구 상태다 |
| 미완료 | 실제 브랜드의 허가된 정정 한 건, 웹·새 카드·기존 재고/라벨 확인과 Shopify 기준 업무·총비용 비교 | PM이 참여자를 정한 뒤 브랜드 품질/출고 담당·UX·QA·Support 역할 범위 확정 |
| 미확인 | 참여 브랜드·제조/수입 책임·구매 권한·반복 정정/손실·사용/지불 의사·고객 일정·자료 담당·실제 배정. 인터뷰·관찰·유료 실험·외부 계정 실행 각 0건 | PM이 #289에서 참여자·증거 확보 담당과 실제 배정 근거를 확인. 조직 전체의 담당 부재로 단정하지 않음 |
| 해당 없음 | 이 조사에서 법규 적합성 판정·고객 연락·상품/라벨 수정 실행·구현·계약·가격·제품 전체 출시 판정 | 기술 인수 #322, 사업 판단 #296 |

새 이슈·출시 필수 조건은 추가하지 않는다. 다음 질문 후보: **MR-26 — 전문 뉴스레터가 스폰서 문안의 승인본과 실제 이메일·웹 게시본을 대조하는 일에 별도 구매 이유가 있는가?** [MR-06](Market-Research-2026-09-20-06)의 일반 원문 재사용, [MR-12](Market-Research-2026-09-23-12)의 캠페인 승인과 겹치는지 먼저 확인한다.

출처·검증 한계: 외부 URL은 위 해당 행에서 2026-09-23 확인했다. Shopify 가격은 미국 영어/USD 공개 표시이며 국가·청구 방식·실제 계약이 다를 수 있다. FTC는 미국 적용 범위의 공식 규칙이며 개별 법률 자문이나 합격 판정이 아니다. Shopify Order Printer 앱 소개 페이지의 본문 직접 열람은 캐시 오류로 실패했다. 기능 판단은 접근 가능한 Shopify Help Center의 템플릿·변수 문서로 제한했다. npm은 버전 메타데이터만 조회했고 tarball 설치/실행 증거는 아니다.

게시 인계: [시장 연구 #326 댓글](https://github.com/barocss/barocss-editor/issues/326#issuecomment-5789356077), [고객군 Discussion #287 댓글](https://github.com/barocss/barocss-editor/discussions/287#discussioncomment-18561974). 두 게시의 작성 계정 `easylogic`을 확인했다. 회차 문서 작성·인계 확인: **2026-09-23T05:02:37Z**. 최종 Wiki 게시 commit과 완료 UTC는 로컬 운영 상태에 기록한다.
