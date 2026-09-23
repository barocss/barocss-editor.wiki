# MR-21 — 보드게임 규칙 정정의 웹·PDF·인쇄판 일치

- 질문: 보드게임 규칙 개정 뒤 웹 FAQ와 인쇄 규칙서 정오표의 일치에 Wonffice의 별도 구매 이유가 있는가?
- 범위: 미국의 영어권 보드게임 출판사가 출시한 한 게임의 규칙 정정 **한 건**을 웹 규칙/FAQ, 다운로드 규칙서 PDF, 기존 인쇄판 안내, 차기 인쇄 원고에 반영하는 가상 업무. 사용자 후보는 규칙 편집자·제작 담당·고객지원 담당, 구매자 후보는 출판사 운영/제작 책임자다. 실제 고객·구매자·빈도·예산·접근 경로는 미확인이다.
- 기준: 원격 `main` `94a9496826d0ea5b1cd06714ff4da45aef7ec8af`. 공식 출처 확인일 2026-09-23 UTC. 고객 인터뷰·업무 관찰·유료 실험·외부 계정 실행 각 0건. MR-08은 게임 **커뮤니티 공지**를 다뤘고, 이 회차는 규칙의 **인쇄판별 정정**에 한정한다.
- 판단: **별도 상품 우선순위 상향은 보류한다.** 실제 출판사는 웹 규칙·정오표·PDF·인쇄판별 수정 자료를 이미 제공한다. Wonffice는 편집 모듈을 재사용할 수 있지만 규칙 ID·인쇄판별 적용·승인본 대조·PDF/인쇄 원고 전달을 검증하지 않았다. 출판사의 남은 수작업 비용과 구매 권한을 먼저 확인해야 한다.

## 고객·시장 근거

| 단계 | 확인 사실·공급자 주장 | 추론·미확인 |
| --- | --- | --- |
| 시장·반복 업무 | 미국 [Leder Games 자료실](https://ledergames.com/pages/resources)은 Root의 규칙서 PDF, 웹 Rules and Errata, Update Kit을 별도 항목으로 제공한다. Ahoy에도 규칙서 PDF와 웹 Rules & Errata가 있다(2026-09-23 확인). [Stonemaier Vantage 수정 팩](https://store.stonemaiergames.com/products/vantage-trails-and-sails-update-pack-for-first-and-second-printings)은 1·2쇄용 수정 책자/카드를 판매하고, 변경이 3쇄부터 반영된다고 설명한다. 이는 각 **공급자의 공개 업무 사례**이지 시장 전체 빈도가 아니다. | 정정 승인→웹 규칙/FAQ→다운로드 PDF→구판 안내→차기 인쇄 원고의 적용 상태를 대조하는 반복 업무는 **가설**이다. 실제 횟수·소요 시간·오류율은 없다. 이미 배포된 상자 속 종이는 온라인 수정으로 바뀌지 않는다. |
| 사용자·구매자 | Leder는 PDF, 웹 정오표, Update Kit을 공개한다. Stonemaier는 인쇄판별 수정 팩을 구분한다. | 규칙 편집자가 내용, 제작 담당이 인쇄판, 지원 담당이 질문을 다룬다는 **역할 가설**이다. 실제 승인권자·구매권자·업무 분장은 미확인이다. |
| 현재 대안 | [Vantage 공식 Rulepop](https://vantage.rulepop.com/)은 검색 가능한 규칙·FAQ·Errata와 개별 규칙 링크, 변경 기록을 제공한다. Stonemaier는 [무료 Rulepop](https://store.stonemaiergames.com/products/vantage-trails-and-sails-update-pack-for-first-and-second-printings) 사용자는 실물 수정 카드가 필수는 아니라고 설명한다. Leder의 웹 Rules Library는 인쇄판 매개변수를 가진 URL로 연결된다. 별도의 인쇄 레이아웃 도구로 [Adobe InDesign](https://www.adobe.com/products/indesign/plans.html)을 사용할 수 있다. | Rulepop·출판사 CMS·InDesign·체크표가 실제 고객의 대안인지, 그 사이에 남는 정합성 문제가 있는지는 계정·업무 관찰 전에는 모른다. Leder Rules Library는 이 조사 환경에서 JavaScript를 요구하여 실제 판별 동작을 검사하지 못했다. |
| 재사용 가능한 현재 코드 | 원격 `main`의 [Site README](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-site/README.md)는 편집·재사용 콘텐츠·내보내기를 설명하고 영구 저장, 자산, 배포, 접근 제어는 호스트에 맡긴다. [Word README](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-word/README.md)는 편집·레이아웃과 호스트 측 페이지 측정/저장을 설명한다. [Workspace README](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/packages/office-workspace/README.md)는 브라우저 로컬 보관이며 계정·클라우드 저장·권한·실시간 협업을 제공하지 않는다고 명시한다. | 규칙 ID, 인쇄판별 적용 관계, 승인 이력, FAQ/웹/PDF/인쇄 원고의 자동 일치, 외부 게시와 고객지원 연동은 **현재 검증 기능이 아니다**. 문서 편집·내보내기와 실제 PDF 품질·인쇄소 전달은 다르다. |
| 공개 버전·라이선스 | 2026-09-23 앞선 MR-20에서 npm registry 메타데이터로 `@barocss/office-site`, `@barocss/office-word` 각각 `0.1.2`를 확인했다. 원격 `main`의 [MIT 라이선스](https://github.com/barocss/barocss-editor/blob/94a9496826d0ea5b1cd06714ff4da45aef7ec8af/LICENSE)를 확인했다. | 이번 회차의 npm 실시간 재조회는 응답이 없어 중단했다. 공개 버전의 **현재 유지 여부**, tarball 설치/실행, 원격 `main`과의 동일성은 미확인이다. 라이선스와 별개로 호스팅·PDF 검수·인쇄·지원 비용이 든다. |

## 도입 위험과 과금·손익 민감도

첫 도입 경로 **가설**은 기존 규칙 편집·출판 도구를 유지하며 최근 정정 한 건에 `규칙 ID / 내용 승인본 / 적용 인쇄판 / 웹 FAQ / 배포 PDF / 구판 안내 / 차기 인쇄 원고`의 종료 조건을 붙여 수동 대조하는 것이다. 그 결과 대조 비용이 반복해서 남고 고객이 접근을 허용할 때만 도구 연동·승인 이력·차이 표시를 범위 변경으로 제안한다. 게임 규칙의 옳고 그름, 저작권 허가, 카드·구성품 교체, 번역 검수는 출판사가 판단한다. 웹 수정은 구판 플레이어의 접근이나 실제 상자 구성품 교체를 증명하지 않는다.

[Adobe InDesign 미국 가격](https://www.adobe.com/products/indesign/plans.html)은 Teams 한 사용자당 **월 USD 37.99, 연간 계약·월 청구**로 표시된다(2026-09-23 확인). `37.99 × 12 = USD 455.88`은 세금·변동·추가 앱을 제외한 표시 기준의 연간 청구액이다. 개인용은 월 USD 22.99, 연간 계약·월 청구로 별도 표시된다. [Stonemaier 수정 팩](https://store.stonemaiergames.com/products/vantage-trails-and-sails-update-pack-for-first-and-second-printings)의 USD 5.00은 **소비자 실물 액세서리 표시 가격**이며 출판사의 편집 소프트웨어 지출이나 Wonffice 지불 의사가 아니다. 무료 Rulepop도 대안이다. 가격 페이지의 실제 계약·세금·지역 제공·구매 내역은 확인하지 않았다. Wonffice 가격은 제안하지 않는다.

순편익 **가설식**: `적격 정정 건수 × (기존 웹·PDF·구판/차기 인쇄판 대조 시간 − 시험 방식의 같은 시간) × 실제 시간당 비용 + 실제 확인된 오정정·재인쇄·지원 손실 감소 − (도구·CMS/Rulepop 연동·호스팅·PDF/인쇄 검수·교육·지원·복구 비용)`. 모든 고객 입력값은 미확인이다. 기존 Rulepop·InDesign·체크표가 충분하거나 연동/재검수 비용이 크면 순편익은 0 이하일 수 있다. 결제 의사도 없다.

| 출시 시점 변수 | 출처·확인일·범위 | 영향·상태·재확인 |
| --- | --- | --- |
| 무료 웹 규칙·FAQ·정오표와 인쇄판별 수정 자료 | [Rulepop](https://vantage.rulepop.com/), [Leder 자료실](https://ledergames.com/pages/resources), [Stonemaier 1·2쇄 수정 팩](https://store.stonemaiergames.com/products/vantage-trails-and-sails-update-pack-for-first-and-second-printings), 2026-09-23; 미국/영어 사례 | 차별화·연동 비용에 영향. 실제 고객의 채택 여부 **미확인**. 고객 비교 직전 기능·지원 조건 재확인. |
| Adobe 인쇄 레이아웃 구독료 | [미국 요금](https://www.adobe.com/products/indesign/plans.html), 2026-09-23; USD, 연간 계약·월 청구 | 기존 비용·대체 가능성에 영향. 고객 실제 계약 **미확인**. 구매 실험 직전 재확인. |
| 해당 출판사의 차기 인쇄·편집 승인·출시 일정 | 고객 자료 없음, 2026-09-23 | 출시 시점 영향 **미확인**. PM이 참여자 확보 후 확인하며 날짜를 만들지 않음. |

## 미검증 가설과 검증·중단 조건

- **사용 가설:** 권한을 가진 출판사가 공개 가능한 과거 정정 한 건의 승인본·구판/차기 인쇄판 식별·웹 FAQ·PDF·인쇄 원고를 제공하고, 기존 방식과 시험 방식에서 같은 종료 조건을 관찰할 수 있다. 유출 위험이 있는 원고는 공개 GitHub에 올리지 않는다.
- **지불 가설:** 권한 있는 구매자가 기존 도구·지원/재인쇄 비용과 비교한 조건부 유료 시험에 실제로 동의하고 결제가 확인되어야 한다. 소비자 수정 팩 판매, 무료 웹 이용, 관심 표현은 B2B 소프트웨어 지불 의사가 아니다.
- **중단 조건:** 인쇄판마다 텍스트 의미가 달라 단일 승인본이 성립하지 않거나, 현재 체크표+Rulepop+InDesign이 같은 정확도를 더 적은 총비용으로 제공하거나, 시험 도구의 재입력·검수·지원 비용이 절감분보다 크면 별도 상품 가설을 보류한다.
- **중복·실행:** MR-08의 게임 공지와 구분한다. 새 이슈는 만들지 않는다. 고객 확보는 [#289](https://github.com/barocss/barocss-editor/issues/289), SDK·호스트 검증은 [#294](https://github.com/barocss/barocss-editor/issues/294), 사업 모델은 [#296](https://github.com/barocss/barocss-editor/issues/296), 계측은 [#297](https://github.com/barocss/barocss-editor/issues/297), 기술 출시는 [#322](https://github.com/barocss/barocss-editor/issues/322)를 재사용한다. 고객 연락·구현·인쇄 발주는 이 조사 범위 밖이다.
- **다음 담당:** Product Master PM이 #289에서 적격 출판사 접근 근거, 공개 가능 자료 범위, 편집·제작·구매 책임자와 **실제 배정 근거**를 확인해야 한다. 이번 조회에서 배정·직접 참여는 확인되지 않았다. PMF는 참여 이후 같은 정정의 현재 방식/시험 방식 자료를 비교한다. 새 기능은 PM에 범위 변경으로만 제안한다.

## 성과 측정 제안

[Measurement-Contract](Measurement-Contract)의 `task_attempt`와 내보내기·외부 공개·인쇄물 실제 반영 구분을 따른다. 적격 정정의 정의, 시험 기간, 비용 항목, 합격/중단선을 PM이 관찰 **전에** 정한다. 아직 실제 참여·출시 후 자료는 없다.

| 지표 | 대상 집단·기간 | 분자 / 분모 | 자료 출처·담당 |
| --- | --- | --- | --- |
| 독립 정정 완료 | 동의한 출판사의 적격 정정; 사전 지정 관찰 기간 | 도움 없이 승인본·웹 FAQ·배포 PDF·구판 안내·차기 인쇄 원고를 판별 확인한 정정 / 시작한 적격 정정 | 비식별 대조표·승인된 결과 기록. PM 범위 결정, PMF 관찰, QA 종료 판정 검토. 미완료를 빼지 않음. |
| 판별 불일치 | 같은 정정의 사전 지정 규칙 항목·적용 인쇄판 | 승인본과 다른 웹/PDF/인쇄판별 항목 / 확인 대상으로 정한 항목 | 대조표·버전 표기. PMF 집계, 출판사 편집자 판정. 미검사는 0으로 채우지 않음. |
| 첫 가치 시간·총비용 | 같은 종류의 적격 정정; 기존/시험 방식 비교 기간 | 승인 시점→검증된 결과물 확보 시간; 편집·대조·PDF/인쇄 검수·지원·복구 비용 / 적격 정정 | 관찰 시각·허용된 비용 기록. PMF 집계, PM이 운영 자료 담당 실제 지정. |
| 조건 제안→유료 전환 | 동일 조건을 제안받은 적격 출판사; PM이 정한 제안 후 기간 | 결제 확인 출판사 / 조건 제안을 받은 적격 출판사 | 승인된 제안·결제 기록. PM이 실제 담당 지정. 현재 분모 0, **미확인**. |
| 반복 업무·유료 유지 | 첫 정정 완료 출판사의 다음 실제 정정 주기와 계약 갱신 도래 시점 | 다음 새 정정 완료 출판사 / 후속 시점 도래 출판사; 갱신 확인 출판사 / 갱신 도래 유료 출판사 | 최소화한 업무·결제 기록. PM 기간·담당 결정, PMF 이전 가설과 비교. 단순 접속 제외. |

조회 범위는 공식 출판사·경쟁사 자료, 원격 `main`, 앞선 공개 npm 메타데이터, 기존 Wiki·이슈·Discussion이다. 출시 후 사용·전환·유지 자료는 **미확인**이다. 자료가 생기면 이 회차의 “판별 대조 잔여 비용” 가설과 같은 고객군·버전·기간의 실제 결과를 비교하고 유지·수정·보류 이유를 기록한다.

## 상태와 다음 질문

| 대상 | 상태 | 다음 담당 |
| --- | --- | --- |
| 공식 출판 사례·대안·현재 코드 경계·가격 조건·반증 조건 조사 | 준비 완료 | Product Master PM이 후보 순서 판단 |
| 실제 정정 건의 판별 대조·작업/지원 비용 비교 | 미완료 | PM이 #289 참여·자료 담당 지정 후 PMF/QA 협의 |
| 구매자·빈도·사용/지불 의사·인쇄 일정·실제 배정 | 미확인 | Product Master PM |
| 기능 구현, 가격·계약·출시 결정, 제품 전체 준비 판정 | 해당 없음 | PM이 별도 범위 판단 |

다음 후보: **MR-22 — 독립 TRPG 출판사의 개정 규칙 PDF와 유료 구매자 업데이트 전달에 별도 가치가 있는가?** 규칙 판별 가설과 겹치므로, 시작 전 중복을 다시 확인한다. [시장 연구 #326](https://github.com/barocss/barocss-editor/issues/326)과 [고객군 Discussion #287](https://github.com/barocss/barocss-editor/discussions/287)에서 이어간다.

조사 문서 완료 시각(UTC): `2026-09-23T03:52:10Z`. 게시 기록: [시장 연구 이슈 보완](https://github.com/barocss/barocss-editor/issues/326#issuecomment-5788659676), [기존 고객군 토론](https://github.com/barocss/barocss-editor/discussions/287#discussioncomment-18561499).

### PM 후속 판단 · 2026-09-23T03:55:56Z

Product Master PM의 이 작업 내 회신은 [#289](https://github.com/barocss/barocss-editor/issues/289)의 최신 본문·댓글에서 접근 가능한 출판사, 최근 정정 자료, 승인자·구매자·증거 확보 담당의 **실제 배정 근거가 확인되지 않았다**고 판정했다. 따라서 MR-21의 공개 조사만 **준비 완료**, 고객 검증은 **미확인**으로 유지한다. 첫 alpha·출시 필수·우선 고객 과제로 올리지 않는다. 기존 오피스 단일 문서 개정의 교육·운영 안내 후보는 동순위 가설로 보존한다. 출판사 참여와 공개 가능한 실제 정정 한 건이 확보되면 #289에서 비교 대상 승인본, 적격 정정·기간, 판별 불일치·시간·총비용, 중단선을 관찰 전에 고정한다. 이 회신으로 새 구현·가격·고객 연락을 배정하지 않았다. PM 회신은 별도 공개 URL이 없는 작업 내 전달이며, 고객 참여의 근거가 아니다.
