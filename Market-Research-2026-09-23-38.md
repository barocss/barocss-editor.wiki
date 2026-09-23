# MR-38 — 기사 제목 정정 뒤 자체 웹과 Apple News 표시 대조

확인일: **2026-09-23 UTC**. 질문: **기발행 기사 제목을 정정한 뒤 자체 웹 원문과 Apple News 기사·피드가 승인 제목과 일치하는지 검수할 별도 구매 이유가 있는가?** 범위는 미국 영어권의 소규모 **전문 보도 매체**가 이미 승인받은 Apple News 채널에 CMS로 전달한 Apple News Format(ANF) 기사 한 건이다. 기사 제목 정정에 한정하며 자체 웹 CMS와 Apple News의 실제 연결 방식·권한은 고객별 **미확인**이다. 기준 원격 `main`: `41df1b8618d395d998de4402dee67760fdd564fa`. 인터뷰·업무 관찰·유료 실험·Apple News 계정 실행은 각 **0건**이다.

**판단 제안:** 별도 Apple News 게시/정정 상품은 보류한다. Apple News Publisher·API, CMS 플러그인·선호 공급자가 이미 기사 수정 경로를 제공한다. 다만 Apple 공식 문서상 **News Publisher에서 수동으로 바꾼 제목은 ANF 파일의 동등한 값보다 우선하고, ANF 파일을 다시 바꿔도 그 override가 남는다.** 고객에게 CMS 수정만으로 끝난다고 안내하면 피드 제목이 낡을 수 있다. 실제 매체에서 이 문제가 반복되는지 확인한 뒤에만 **승인 제목 대 웹 원문·Apple 기사·피드 관측 결과**를 기록하는 검수 업무를 조건부 후보로 둔다. 새 alpha 필수 범위, 가격, 유료 고객 수요는 확정하지 않는다. [MR-06](Market-Research-2026-09-20-06)의 뉴스레터/웹 동시 발행, [MR-26](Market-Research-2026-09-23-26)의 후원 이메일/웹 표시, [MR-29](Market-Research-2026-09-23-29)의 팟캐스트 RSS, [MR-13](Market-Research-2026-09-23-13)의 도움말 정정과 배포 대상·수정 상태가 다르다.

## 1. 고객·시장 근거

| 단계 | 확인 사실·공급자 주장과 가설의 경계 |
| --- | --- |
| 시장과 자격 | [Apple의 발행 범위](https://support.apple.com/en-au/guide/news-publisher/apde42330c66/icloud)는 Apple News가 호주·캐나다·영국·미국의 전문 보도 간행물을 대상으로 하며 개인 블로그/포트폴리오나 주로 판촉하는 발행물은 의도한 대상이 아니라고 설명한다. 미국 매체/승인 채널을 고객 **가정**으로 둔다. 실제 적격 고객 접근은 없다. |
| 사용자·구매자 **가설** | 편집자가 승인 제목을 정하고 웹 CMS 담당이 원문을 고친다. Apple News 채널 권한자가 별도 반영·검수하고 편집/운영 책임자가 반복 검수 비용을 승인할 수 있다. 실제 인력 분담·예산·결정권·정정 빈도·영향은 **미확인**이다. |
| 반복 업무 **가설** | 오류 확인→제목/정정 표시 승인→웹 CMS 수정→Apple News용 ANF 또는 News Publisher 수정·게시→Apple 기사와 피드 제목 확인→미일치/지연/실패 복구. 제목이 본문·피드·자체 웹에서 각각 어디에 표시되는지는 고객 과제에서 고정해야 한다. |
| Apple의 기존 대안 | [News Publisher 수정 안내](https://support.apple.com/en-sg/guide/news-publisher/apd678c01b8c/icloud)는 CMS/직접 코딩 기사와 News Publisher 안에서 생성한 기사의 편집 경로를 구분한다. CMS 기사에서는 수정본 업로드, 피드용 제목·요약·썸네일·canonical URL 직접 편집이 가능하다. News Publisher에서 설정한 override는 ANF `article.json`을 다시 바꿔도 유지되며 Revert로 원래 값을 복원할 수 있다. 공급자 문서의 동작 설명이며 고객 계정 재현이 아니다. |
| 전달 상태 | [Apple CMS 연결 안내](https://support.apple.com/en-sg/guide/news-publisher/apd88c8447e6/icloud)는 CMS→Apple News API/플러그인/선호 공급자 경로와 기사 조회·업데이트를 설명한다. 앱 도착 시간은 기사 복잡도·이미지 수에 따라 달라진다고 한다. [API Article 상태](https://developer.apple.com/documentation/applenewsapi/article)는 `PROCESSING_UPDATE`와 `FAILED_PROCESSING_UPDATE`에서 **이전 버전이 계속 보일 수 있음**을 설명한다. 업데이트 요청 성공·원문 CMS 저장·Apple 앱 표시를 같은 완료로 세지 않는다. |
| 권한·공개 | [ANF 발행 안내](https://support.apple.com/en-gb/guide/news-publisher/apd0a5061577/icloud)는 발행 멤버 역할을 Administrator 또는 Editor in Chief로 제한한다. [API 메타데이터](https://developer.apple.com/documentation/applenewsapi/update-article-metadata-fields)는 최신 revision 토큰을 요구한다. 승인/발행 권한과 동시 수정 충돌을 도입 조건으로 둔다. 이 연구에서 API 키·로그인·고객 기사는 읽지 않았다. |
| 현재 경쟁 | Apple의 기본 편집 경로, 기존 CMS 플러그인과 [Apple 선호 공급자 목록](https://developer.apple.com/apple-news/providers/), 수동 체크리스트가 대안이다. 선호 공급자의 가격·고객 사용 여부는 확인하지 않았다. 공급자 목록은 서비스 존재 근거이지 고객 만족·구매 의사 증거가 아니다. |

공식 문서 확인일은 모두 **2026-09-23 UTC**, 지역은 Apple News 발행 가능 국가 중 이번 가정인 **미국**이다. 애플의 [News Partner Program](https://developer.apple.com/apple-news/program/) 15% 수수료 조건은 적격 앱 구독 발행자에게만 적용되는 **공급자 조건**이다. 별도 Apple News Publisher/플러그인 총가격, 실제 고객 광고·구독 매출과 계약 조건은 확인하지 않았다. Apple News 독자 구독료나 매체 광고 매출은 Wonffice의 수취액이 아니다. 플랫폼 문서를 실제 사용 의사나 지불 의사로 계산하지 않는다.

**실제 기능과 계획 경계:** 기준 main의 [Note 패키지](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/packages/office-note/README.md)는 문장 초안·편집 세션 후보이고, [Site 패키지](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/packages/office-site/README.md)는 페이지 편집·HTML 내보내기 후보이다. Site 호스트는 저장·자산·배포·접근 제어를 따로 제공해야 하며 HTML 생성만으로 자체 웹 게시나 Apple News 업데이트가 되지 않는다. Note→Site는 [독립 사본 생성 경로](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/packages/office-workspace/src/workspace.ts#L139)이며 자동 동기화가 아니다. Apple News Format 직렬화, News Publisher/API 연결, revision/state 조회, 피드 제목 관측은 이번 소스 범위에서 현재 기능으로 확인하지 못했다. 기준 main의 Note·Site 선언은 각 `0.1.2`; 2026-09-23 조회한 npm 공개 [Note](https://www.npmjs.com/package/@barocss/office-note)·[Site](https://www.npmjs.com/package/@barocss/office-site) 메타데이터도 각 `0.1.2`/MIT이다. npm tarball 설치·실행과 main 동작 동일성은 **미확인**이다. [MIT 라이선스](https://github.com/barocss/barocss-editor/blob/41df1b8618d395d998de4402dee67760fdd564fa/LICENSE)의 공개 사용과 유료 도입·호스팅·연동·지원은 분리한다. [#291](https://github.com/barocss/barocss-editor/issues/291) 원본 추적과 [#337](https://github.com/barocss/barocss-editor/issues/337) 전달 기록은 **제안/계획**이며 Apple News 검수 구현이 아니다.

**도입 경로 가설:** PM이 사용 허용을 받은 매체의 비민감 과거 제목 정정 한 건을 선택한다. 기존 CMS·News Publisher 경로와 승인 제목/수정 시각을 확인하고, 기존 방식으로 자체 웹·Apple 기사·피드 제목을 검사한다. 새 도구를 쓰더라도 게시 권한과 API 비밀을 가져오지 않는 상태 코드·URL 대응 기록부터 비교한다. 실제 고객 계정 접근·기사 수정·고객 연락은 이번 승인 범위에 없다.

## 2. 도입 위험과 출시 시점

| 조건 / 공식 출처·확인일 | 영향과 상태 | 재확인 시점·담당 역할 |
| --- | --- | --- |
| Apple News 전문 매체·4개 국가 대상 / [발행 정책](https://support.apple.com/en-au/guide/news-publisher/apde42330c66/icloud), 2026-09-23 | 대상 고객 자격과 지역을 좁힌다. 미국 가정 외 실제 채널 승인 **미확인** | PM이 참여 조직을 정할 때 / PM·Apple 채널 소유자 |
| CMS/ANF 수정과 News Publisher override / [수정 안내](https://support.apple.com/en-sg/guide/news-publisher/apd678c01b8c/icloud), 2026-09-23 | CMS가 맞아도 피드 제목 override가 남을 수 있다. 고객의 override 사용 **미확인** | 첫 고객 과제 설계 전, Apple 문서 변경 시 / 편집 책임자·QA |
| API 처리·기존 버전 표시 / [CMS 연결](https://support.apple.com/en-sg/guide/news-publisher/apd88c8447e6/icloud), [상태](https://developer.apple.com/documentation/applenewsapi/article), 2026-09-23 | 처리 중/실패를 일치 완료로 오판할 수 있다. 실제 지연·접근 권한 **미확인** | 관측 시각/재시도 종료 조건 고정 전 / Apple 운영 담당·QA |
| 발행 역할·revision / [발행 안내](https://support.apple.com/en-gb/guide/news-publisher/apd0a5061577/icloud), [메타데이터](https://developer.apple.com/documentation/applenewsapi/update-article-metadata-fields), 2026-09-23 | 담당이 발행할 권한이 없거나 충돌하면 수동 복구/지원비가 늘 수 있다. 실제 사람 배정 **미확인** | 도입/계정 실험 전 / PM·Apple 채널 소유자 |
| 고객 뉴스 정정·구독/광고·출시 일정 | 고객 자료 없음. 시급성·계약·수익 영향·일정 **미확인** | Product Master PM이 #289 참여자·증거 담당을 지정할 때 |

문서의 '변경이 live'라는 설명은 **현재 기사를 읽는 사람까지 곧바로 갱신된다**는 뜻이 아니다. Apple은 기존에 기사를 보고 있지 않은 사람에게 변경이 적용된다고 설명한다. 게시자 화면의 저장 또는 API 응답으로 독자별 도달을 확정하지 않는다. 모바일 화면 설계·크기 검사는 하지 않는다.

## 3. 미검증 가설·과금·손익

구매 가설은 ‘더 빨리 제목을 쓰기’보다 **승인 제목과 웹·Apple 기사·피드 표시가 같은지 놓치지 않고 판정하는 시간/오류 비용**이다. 편집 책임자가 이 비용을 예산으로 인정할지는 **미확인**이다. 현재 Apple의 수동 override·API 상태·플러그인·체크리스트가 강한 대안이다. 유료 경로 후보는 비민감 검수 기록의 팀 도입/지원이며 가격·청구·약속은 정하지 않는다.

| 검증 가설 | 필요한 직접 증거 | 보류/중단 조건 |
| --- | --- | --- |
| 제목 정정이 반복되고 손실이 있다 | 적격 매체의 최근 완료된 정정, Apple News 게시 경로, 재정정·독자/광고주 문의·복구 시간, 구매권자 | Apple 배포가 없거나 정정이 드물다 |
| 수동 override가 실제 장애다 | 해당 기사 ANF 원본·News Publisher override 상태와 허용된 피드 관측, Apple 업데이트 상태 | 고객이 override를 쓰지 않거나 CMS 기본 경로만으로 완료된다 |
| 별도 검수가 기본 대안보다 낫다 | 같은 기사·승인 제목·종료 조건으로 기존 CMS/Apple/체크리스트와 후보 기록의 전체 시간·누락·재작업·교육/지원비 | 새로운 검수 기록의 이동·교육·권한 비용이 절감보다 크다 |
| 유료 운영이 가능하다 | 실제 구매권자 반응, 도입/지원 시간, 플랫폼 정책·API·호스팅 비용 | 고객별 수작업 대행이나 긴급 정정 지원 원가가 수취액을 넘는다 |

**고객 순편익 민감도(가정식):** 월 적격 정정 `N` × 한 건의 **전체 순절감 시간** `t` × 고객 시간 가치 `v` + 피할 수 있는 실제 재정정 비용 `E` − 추가 도구비 `P` − 월 환산 교육/연동비 `I` − 권한·호스팅·지원의 증가분 `C`. 조건은 `N×t×v+E > P+I+C`. `t`에는 자체 웹 게시·Apple 반영·기사/피드 관측·실패 복구를 모두 포함하며, 같은 시간이나 오류를 `E`로 다시 세지 않는다. 고객 입력이 없어 숫자 ROI는 계산하지 않는다. **공급자 순편익(가정식):** 실제 Wonffice 수취액 `R` − 인프라/결제 `O` − 지원 시간 `h×원가 c` − 개발·영업·온보딩 배분 `F`. Apple/고객 광고·구독 수입, MIT 공개 패키지 다운로드를 `R`로 세지 않는다.

## 4. 성과 측정 제안

기존 [#289 고객 과제](https://github.com/barocss/barocss-editor/issues/289), [#294 SDK 도입](https://github.com/barocss/barocss-editor/issues/294), [#296 사업 모델](https://github.com/barocss/barocss-editor/issues/296), [#297 계측](https://github.com/barocss/barocss-editor/issues/297), [Measurement-Contract](Measurement-Contract)를 재사용한다. **#289 후속 과제 제안(미실행):** 목적은 CMS+News Publisher/API+체크리스트에 비해 검수 기록이 증분 가치를 주는지 판정하는 것이다. 범위는 PM이 동의한 적격 매체의 비민감 과거 제목 정정 한 건 또는 합성 과제다. 시작 전 승인 제목, 원문 URL, ANF/News 기사 식별, 피드 위치, override 여부, 관측 시각·종료 조건을 고정한다. 완료 기준은 웹 원문/Apple 기사/피드의 승인 제목 일치·불일치·확인 불가와 게시 처리 중/실패를 구분하고 도움·복구·지원비를 기록하는 것이다. 검증은 동일 자료·종료 조건에서 기존 방식과 후보 기록의 전체 경과·누락·재작업·교육/지원비 비교다. 계정 실험은 실제 채널 권한과 자료 보호 담당을 확인한 뒤 별도 승인 범위에서만 한다.

| 지표 | 대상 집단·기간·분자/분모 | 자료 출처·담당 역할 제안 |
| --- | --- | --- |
| 독립 업무 완료 | 적격 기발행 ANF 기사 제목 정정 과제, 한 정정 회차. 도움 없이 승인 제목→웹/Apple 기사/피드 관측을 확인한 과제 / 시작한 적격 과제 | 사전 고정 과제표·비식별 관찰, UX·QA; PMF 해석. 실패·도움·검사 불가도 기록 |
| 제목 일치 | 사전 지정 웹·Apple 기사·피드 위치에서 승인 제목과 맞는 관측 항목 / 사전 지정 검사 대상 항목; 수정 반영 직후와 정한 재확인 시점 | 승인 제목 표지·허용된 공개 URL/계정 관측, 편집 책임자·QA. 미관측은 일치로 세지 않음 |
| 처리 상태·첫 가치 | Apple 업데이트가 LIVE 등 사전 정한 종료 상태에 도달하고 세 표시가 맞는 과제 / 업데이트를 시도한 과제; 승인부터 최종 확인까지 전체 경과 | Apple API/Publisher 상태가 허용된 경우와 시각 기록, Apple 운영 담당·QA. 저장/요청 수락은 독자 표시 성공이 아님 |
| 실제 사용 전환·반복 | 합의한 기간 안 새 적격 제목 정정을 수행한 팀 / 그 기간 시험 사용에 동의하고 정정 기회가 온 팀; 초기 활성 팀 중 다음 정정에 재사용한 팀 / 다음 기회가 온 초기 활성 팀 | 고객 정정 주기·기간을 PM이 과제 전 고정, PMF·Growth. 업무 기회 없음·무응답 별도 |
| 제안→유료 전환·유지 | 동일 가격·기간·지원 조건 제안 뒤 결제가 확인된 구매자 / 그 제안을 받은 적격 구매자; 갱신 결제 고객 / 갱신 시점 도래 고객 | 비공개 제안·결제·환불 기록, PM·사업 담당. 실제 자료 담당·배정 **미확인** |
| 지원 부담 | 정정 회차별 플랫폼 확인·재시도·긴급 복구·교육·지원 시간 / 관찰한 적격 정정 회차; 같은 기간 | 비식별 지원·운영 기록, Support·PMF. 매출과 별도 원가로 계산 |

실제 사용·전환·유지·결제 자료는 없다. 분모가 없으면 0%가 아니라 **미확인**으로 남긴다. 출시 뒤 근거가 나오면 대상 버전·기간·누락을 고정하고 이전 가설과 결과를 나란히 비교해 유지·수정·보류 이유를 기록한다.

## 인계·출처

- **준비 완료:** 공식 Apple 문서, 기준 main·npm 메타데이터, 기존 대안, 비용식, 검증·중단 조건의 공개 조사.
- **미완료:** 실제 고객 제목 정정, 계정의 override/API 상태·독자 표시, 기존 방식 대비 업무/원가 비교.
- **미확인:** 적격 고객 접근, 정정 빈도, 구매자·사용/지불 의사, 실제 채널·일정·요금/계약, PM 참여자·증거 확보 담당 배정.
- **해당 없음:** 이 연구에서 기사 수정·Apple API 호출/키 취급·계약/청구·고객 연락·제품 구현·제품 전체 출시 승인.

다음 담당 역할은 Product Master PM(참여자·자료/권한·실제 증거 확보 담당 배정, 범위 변경 판단), PMF(구매 가설 해석), UX/QA(관찰), Apple 채널 운영자(게시 상태), Support(원가) 제안이다. #289 assignee는 조회 시 0명이었다. 실제 사람 배정 근거를 확인하지 못했으며 조직 전체의 담당 부재라고 단정하지 않는다. 새 후보는 첫 alpha 필수 조건에 자동 추가하지 않는다. 기술 출시 추적은 [#322](https://github.com/barocss/barocss-editor/issues/322)를 재사용한다. 중복 새 이슈는 만들지 않는다.

**공식 출처 장부:** [Apple News 발행 지역·대상](https://support.apple.com/en-au/guide/news-publisher/apde42330c66/icloud), [News Publisher 기발행 기사 수정/override](https://support.apple.com/en-sg/guide/news-publisher/apd678c01b8c/icloud), [CMS·API 연결/처리 시간](https://support.apple.com/en-sg/guide/news-publisher/apd88c8447e6/icloud), [ANF 발행 역할](https://support.apple.com/en-gb/guide/news-publisher/apd0a5061577/icloud), [API 기사 상태](https://developer.apple.com/documentation/applenewsapi/article), [revision 요구](https://developer.apple.com/documentation/applenewsapi/update-article-metadata-fields), [Apple 선호 공급자](https://developer.apple.com/apple-news/providers/), [News Partner Program](https://developer.apple.com/apple-news/program/). 모두 2026-09-23 UTC 확인. Apple 영문 자료의 지역 적용·상품 조건은 위 각 절에 한정한다. 고객 식별자·기사 원문·API 비밀·비공개 계약은 공개하지 않았다.

다음 질문 후보: **독립 음악 레이블의 기발행 곡 가사 정정 뒤 가사 공급자와 스트리밍 서비스 표시를 대조할 구매 이유가 있는가?** [MR-24](Market-Research-2026-09-23-24)의 곡 크레딧 정정과 중복을 먼저 확인한다. 고객 접근 근거가 나오면 공개 후보 순서보다 #289 실제 과제를 우선한다.

연구 본문 완료: **2026-09-23T08:53:43Z**. 기준 main `41df1b8618d395d998de4402dee67760fdd564fa`. Wiki 본문·색인 최초 게시 커밋 `eb410166c42309eeabdc53b97af0cec376f859ba`의 작성자·커미터는 모두 `easylogic <cyberuls@gmail.com>`이다. [#326 연구 인계 댓글](https://github.com/barocss/barocss-editor/issues/326#issuecomment-5791899861)과 [Discussion #287 판단 댓글](https://github.com/barocss/barocss-editor/discussions/287#discussioncomment-18564305)은 게시 후 각각 작성자 `easylogic`과 본문을 확인했다. 실제 고객 수요·유료 전환은 **미확인**이다.
