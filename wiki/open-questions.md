---
title: 미결 질문
description: 아직 해결되지 않은 조사 질문, Source 간 모순, 제품 판단 대기 항목
---

# 미결 질문

해결되지 않은 조사 질문, Source 간 모순, 제품 판단 대기 항목을 관리한다.

## 운영 원칙

- 이 페이지가 Open Question의 단일 기준이다.
- 각 지식 문서의 `Open Questions` 절은 이 페이지의 `OQ-NNN`을 참조하는 지역 목록이다.
- 자동 동기화는 없다. 질문이 추가, 부분 해소, 해소될 때 Agent가 이 페이지와 관련 문서, `wiki/log.md`를 같은 변경에서 갱신한다.
- 상태 표기는 `[ ]` 열림, `[~]` 부분 해소, `[x]` 해소를 사용한다.
- 해소된 질문도 삭제하지 않고 근거 Source, 반영 문서, 해소일을 남긴다.

## 조사 범위

- [ ] `OQ-001` 경제적 구매자와 초기 champion은 데이터 운영자, analytics engineer, PM, QA 중 누구인가? 2026-07-22~23 잠재 고객 인터뷰 2건에서 기획·마케팅 담당자가 인터뷰이였다는 정황이 처음 나왔으나, AI 요약본이고 예산 승인자는 확인되지 않아 여전히 미해결이다.
- [ ] `OQ-002` 첫 MVP outcome은 배포 전 회귀 검증, 운영 파손 경보, 자동 계측 제안 중 무엇인가?
- [ ] `OQ-003` Value Proposition을 검증할 고객 인터뷰와 행동 증거의 최소 기준은 무엇인가? 2026-07-22~23 잠재 고객 인터뷰 2건이 처음 도착했으나 AI 요약본이고 참가자 동의 범위가 별도 문서화되지 않아, 이 사례만으로 최소 기준을 정립하지는 못했다.
- [ ] `OQ-004` 현재 수동 QA·파손 대응·계측 구현에 쓰는 시간과 비용은 얼마인가? 2026-07-22 역할별 페인포인트 분석이 문제의 존재와 일반성을 이름 있는 외부 자료(Trackingplan, RudderStack, House of Martech, incident.io, 원티드랩)로 보강했으나, 타깃 고객의 실제 시간·비용 수치는 여전히 미해결이다. 2026-07-23 잠재 고객 인터뷰 1건에서 이벤트 종량제 요금 상한이 실질적 비용 제약이 된다는 정황이 나왔지만, 익명화를 위해 구체 수치를 기록하지 않았고 표본이 1건이라 여전히 열려 있다.
- [ ] `OQ-005` 요소 지문과 자율 순회가 실제 제품 개편에서 달성해야 할 정확도와 안전 기준은 무엇인가? 특히 서로 다른 요소를 같다고 잘못 잇는 오병합의 허용 상한을 어떻게 정하는가?
- [ ] `OQ-006` 기존 Avo, Amplitude, Segment, GTM과 공존할지 일부를 대체할지 결정해야 한다.
- [~] `OQ-007` 제품 방향을 지지하는 핵심 주장과 가격 정보를 공식 primary Source record로 확장해야 한다. 2026-07-22 기준 Avo, Amplitude, Segment, mParticle, RudderStack, Snowplow/dbt, web-agent benchmark에 더해 ObservePoint, Trackingplan, Heap, PostHog, Amplitude Visual Labeling, Mixpanel Autocapture, Google Tag Manager의 공식 Source가 추가됐다. 다만 가격·tier 최신성, enterprise-only 기능, 공식 접근이 안정적이지 않았던 DataTrue/Tag Inspector 세부 claim, 고객 구매 증거는 남아 있다.
- [ ] `OQ-008` 자율 순회와 요소 지문 가설을 검증할 대표 UI 변경 dataset과 평가 기준은 무엇인가? 명시적 요소, 클릭 핸들러가 붙은 요소, 펼침(스크롤·탭·모달) 내부 요소의 계층별 발견율은 어떤 기준으로 측정하는가?
- [x] `OQ-009` 운영 환경에서 자동 순회가 만드는 합성(봇) 이벤트를 실사용 분석 데이터에서 식별·격리하는 업계 관행과 요구 기준은 무엇인가? **다층 방어가 업계 합의**로 해소(2026-07-27, `SRC-20260727-synthetic-traffic-isolation-practices`). 환경 분리(Amplitude 개발·운영 프로젝트 분리, Segment 환경별 소스·쓰기 키)를 바탕에 두고 접속 정보 필터(조직 IP·사용자 도구 정보)와 이벤트 전용 표시를 겹쳐 쓴다. 처리 방식은 삭제형(Google Analytics 4 자동 제외, Mixpanel `$ignore` 드롭)과 태깅형(Snowplow `spiders_and_robots` 부가 정보)으로 갈리며, 이는 데이터 청결도와 되짚기 가능성의 맞바꿈이다. 합성 트래픽을 만드는 도구는 고정 IP와 알아볼 수 있는 식별자를 제공하되 제외 설정은 고객에게 남기는 것이 통용되는 책임 경계다(ObservePoint). **남는 공백**: 정상 사용자처럼 위장한 합성 트래픽 대응은 관련 업계 표준 원문이 로그인 뒤에 있어 인용할 수 없었고, 이 해소 범위에 포함하지 않았다 — 확인된 목록 기반 필터는 스스로를 봇이라고 밝히는 트래픽에만 작동한다. 반영 문서: [[synthetic-traffic-isolation|합성 트래픽 격리 관행]], [[autonomous-traversal-evaluation|자율 순회 평가 기준]].
- [x] `OQ-010` 화면 증거(스크린샷) 기반 검증에서 개인정보 마스킹과 보존 기한의 업계 관행·규제 요구는 무엇인가? **입력창 기본 마스킹과 사용자 기기 억제**로 해소(2026-07-27, `SRC-20260727-screen-capture-privacy-practices`). 확인한 네 개 도구(Microsoft Clarity, Amplitude Session Replay, PostHog, Mixpanel)가 모두 입력창을 기본으로 가리고, 억제는 사용자 기기에서 일어나 원본이 서버에 도달하지 않는다. Mixpanel은 `password`·`email`·`tel` 등 일부 입력 형식을 설정으로도 되돌릴 수 없게 두고, Amplitude는 어느 마스킹 수준에서도 HTML 속성값(`value`, `placeholder`, `title` 등)은 가리지 않는다고 명시한다. 보존 기한은 Clarity 30일(표본 최대 9개월), Amplitude 기본 30일·최대 12개월, PostHog Free 30일~Enterprise 5년으로 요금제에 달렸으나, 규제(유럽 일반개인정보보호법 제5조 제1항 다목·마목, 개인정보보호법 제3조·제21조)가 요구하는 것은 특정 일수가 아니라 최소 수집·저장 제한·목적 달성 시 지체 없는 파기라는 원칙이다. 마스킹과 보존 기한 변경은 소급되지 않는다. **남는 공백**: FullStory·Hotjar·LogRocket의 기본값은 1차 자료로 확인되지 않아 제외했고, 화면을 그림 파일로 저장하는 방식만 다루는 표준은 찾지 못했다. 반영 문서: [[screen-evidence-privacy|화면 증거의 개인정보 보호]], [[element-event-evidence|요소-이벤트 증거 모델]].
- [x] `OQ-011` 자동 발견·초안 생성 도구에서 사람 승인 대기열이 새 병목이 되는 규모와 이를 다룬 사례는 무엇인가? **"대기열이 차면 사람은 무시하기 시작하고, 해법은 자동 통과 기준을 만들어 사람에게 예외만 보내는 것"**으로 해소(2026-07-27, `SRC-20260727-human-approval-queue-bottleneck`). IDC·FireEye 2021 설문에서 보안 담당자의 3분의 1 이상이 대기열이 가득 차면 알림을 무시했고, Google은 하루 수천 건 규모의 자동 변경을 전담 검토자가 규칙 기반 도구로 심사해 자동 승인하고 이상한 소수만 사람이 보는 구조로 대응했으며, 기계학습 쪽은 신뢰도 임계 기반 자동 라벨링을 정식 완화책으로 연구한다(arXiv 2211.12620). **남는 공백 3건**: (1) 근거가 전부 트래킹 도메인 밖이라 트래킹 특화 처리량 수치는 여전히 없다 — 이 저장소 자료 범위에서 [[avo|Avo]]·[[amplitude-data|Amplitude Data]]는 승인 절차만 문서화하고 병목 규모를 수치로 제시하지 않는다. (2) 이벤트 정의 승인 한 건의 판단 부담이 보안 알림 분류와 같은 급인지 확인되지 않았다. (3) 자동 생성 이벤트 후보의 오탐 비율을 몰라 임계 기반 자동 승인의 실효 커버리지를 추정할 수 없다. 반영 문서: [[human-approval-queue-patterns|사람 승인 대기열 패턴]], [[automation-opportunity|행동데이터 자동화 기회]].
- [~] `OQ-012` Amplitude의 AI 기반 계측 에이전트(`amplitude:taxonomy`, `instrumentation-agent`)는 실제 운영 환경에서 어느 정도 정확도로 이벤트 이름·삽입 위치를 제안하는가? 자율 순회 기반 계측 제안과 경쟁하거나 보완하는 지점은 무엇인가? **부분 해소**(2026-07-27, `SRC-20260727-ai-instrumentation-agents`). 경쟁·보완 관계는 확정됐다 — Amplitude 기능은 저장소 코드와 코드 변경분을 읽는 방식이라 개발 도구(Claude Code, Cursor 등) 안에서 동작하고, 변경분이 없는 이미 배포된 화면의 계측 누락은 구조적으로 볼 수 없다. 따라서 실행 중 화면 순회 방식과는 대체가 아니라 보완 관계이며, 겹치는 지점은 "무엇을 이벤트로 볼 것인가"라는 후보 발견 단계뿐이다. 사람 승인은 구조로 강제된다(PR 에이전트가 원래 가지에 직접 반영하지 않고 사람이 병합). **미해소로 남는 것**: 운영 정확도의 공개 데이터가 없다 — Amplitude 공식 문서·저장소·기술 블로그와 독립 평가 어디에도 수치나 벤치마크가 없었고, 경쟁 도구(PostHog 설치 마법사, Segment 자동 계측)도 마찬가지다. 기능이 2026-03에 공개돼 독립 검증이 축적되지 않은 것으로 보인다. 반영 문서: [[ai-instrumentation-agents|인공지능 계측 에이전트]], [[amplitude-data|Amplitude Data]], [[automation-opportunity|행동데이터 자동화 기회]].
- [x] `OQ-013` GitLab·Wikimedia 수준의 CI 강제(파일명 일치, 삭제 방지, tier별 권한 분리)를 상용 트래킹 플랜 도구(Avo, Amplitude 등)를 쓰는 조직에도 이식할 수 있는가, 아니면 자체 이벤트 카탈로그를 가진 조직에만 적용 가능한가? **부분 이식 가능**으로 해소(2026-07-24, 기존 accepted 페이지 분석). 강제가 일어나는 위치가 다르다 — GitLab·Wikimedia는 조직이 소유한 git 저장소의 CI(파일명=action 일치, 삭제 차단, tier 권한)에서, 상용 도구는 벤더 SaaS의 승인 워크플로(Avo Enterprise 필수 리뷰·강제 표준, Amplitude Data Governor)와 서버단 검증(RudderStack 위반 드롭)에서 강제한다. 기계적 강제·소유권 tier·삭제 보호라는 원리는 이식되지만, 파일명=이벤트명 git 강제 같은 구체 메커니즘은 스키마 정의가 조직 소유 git에 있을 때만 성립한다. 상용 도구 조직은 (1) 벤더 내장 거버넌스(대개 Enterprise 등급, git-기계적 보증보다 약함) 또는 (2) 플랜을 git에 미러링해 자체 CI를 붙이는 우회로만 유사 강제를 얻는다.
- [x] `OQ-014` 행동데이터와 내부 서비스·비즈니스 데이터(개인정보 포함 가능)를 결합 분석하려는 고객 요구가 확인됐다. 외부망 행동 분석 도구와 내부망 서비스 데이터 사이의 결합을 개인정보·보안 요구를 지키며 구현하는 기술적·정책적 방법은 무엇인가? **"결합할 원본 개인정보를 밖으로 내보내지 않는다"**로 해소(2026-07-27, `SRC-20260727-behavioral-internal-data-fusion`). 기술은 세 조각이다 — (1) 수집 단계에서 식별자를 고정 소금값으로 해시해 밖으로는 가명 키만 내보내고(Snowplow 개인정보 가명화 기능은 소금값 고정이 "해시된 개인정보 필드로 조인해야 하는 경우에 결정적"이라고 명시), (2) 신원 해석을 고객 데이터 창고 안에서 수행하며(RudderStack Profiles는 감사·이식 가능한 코드를 고객 데이터 클라우드에서 실행), (3) 필요하면 파이프라인 자체를 고객 클라우드 계정에 둔다(Snowplow Private Managed Cloud·자체 호스팅). 정책 갈림길은 **결합 주체**다 — 개인정보보호법 제28조의3은 "서로 다른 개인정보처리자 간" 가명정보 결합만 지정 전문기관 수행과 반출 승인 대상으로 삼으므로, 한 처리자가 자기 데이터끼리 결합하는 경우는 이 조항 대상이 아니고 제28조의2의 가명정보 처리 특례 범위에서 다룬다. **남는 공백**: 서버 쪽 개인정보 제거 후 서버 간 전송 패턴, 유럽 행동광고 적법근거 판단 사례, 데이터 클린룸·파생값 반출 방식은 1차 자료 확인에 실패해 제외했다. 소금값 보관 위치가 재식별 위험을 좌우하지만 이를 다룬 1차 자료도 확보하지 못했다. 반영 문서: [[behavioral-and-internal-data-fusion|행동데이터와 내부 데이터의 결합]], [[automation-opportunity|행동데이터 자동화 기회]].
- [x] `OQ-015` AI 기반 분석 결과의 신뢰성(할루시네이션 우려)에 실무자가 자동화된 교차 검증 없이 사람이 직접 확인하고 있다는 정황이 나왔다. 업계에서 이 신뢰성 문제에 쓰는 자동 교차 검증 방법이나 관행은 무엇인가? **"진실의 원천 그라운딩 + 결정론적 실행 대조, 사람 점검으로 보완"**으로 해소(2026-07-27, `SRC-20260727-ai-analytics-trust-verification`). 검증된 비즈니스 정의를 함께 주면 정확도가 17~23%포인트 오르고(arXiv 2604.25149), 생성한 질의문을 실제로 실행해 다른 계산 방식의 결과와 대조하는 것이 필요한 이유는 대규모 언어 모델이 실행 오라클 없이는 정답 여부를 스스로 평가할 수 없기 때문이다(arXiv 2604.15163). 상용 도구도 같은 방향이다 — Snowflake Cortex Analyst는 의미 모델과 검증된 질의문 저장소로, Databricks Genie는 Unity Catalog 그라운딩으로 근거를 댄다. **여러 후보의 다수결은 1차 방어선이 될 수 없다** — 자기일관성 검사와 심판 모델 방식은 "할루시네이션에 대한 합의"라는 체계적 편향에 발목을 잡힌다. **신뢰도 조건**: 17~23%포인트 수치는 2026-04 공개된 단일 프리프린트(동료 심사 전, 재현 연구 없음)에서 나왔고, 두 논문 모두 자연어→질의문 변환 과제라 다른 형태의 분석 결과에 그대로 적용되는지는 확인되지 않았다. 벤더의 무오류 주장(ThoughtSpot)과 원문 확인에 실패한 서술(Tableau Pulse, Amplitude 인공지능 도우미, Databricks의 질의문 노출)은 제외했다. 반영 문서: [[ai-analytics-trust|인공지능 분석 결과의 신뢰]], [[behavioral-data-practitioners|행동데이터 운영 실무자]], [[automation-opportunity|행동데이터 자동화 기회]].
- [~] `OQ-016` 자체 구현(Git-as-registry) 방식에서 검증 로직을 직접 만드는 데 드는 실제 개발·유지보수 비용은 얼마나 되는가? 기성 레지스트리(Iglu, Confluent) 대비 총소유비용(TCO) 비교가 필요하다. **부분 해소**(2026-07-27, `SRC-20260727-schema-registry-tco`). 비용 구조는 확정됐다 — 라이선스는 Confluent Schema Registry가 Confluent Community License로 자체 호스팅 상용 운영 무료(경쟁 서비스형 제품 제공만 금지, 보안 플러그인·Schema Linking은 Enterprise), Snowplow Iglu는 상용 운영에 상업 라이선스 필요(SLULA 1.0은 2024-01, 1.1은 2024-12 적용, 이전 릴리스는 Apache 2.0). 운영 비용은 Confluent가 Kafka 클러스터 운영을 전제한다(스키마를 기본 이름 `_schemas`인 단일 파티션 Kafka 토픽에 저장). **자체 구현의 비용은 버전 호환성 검사에 몰리고, 그 크기는 스키마 형식 결정이 좌우한다** — JSON Schema용 공개 도구는 미성숙하고(`getsentry/json-schema-diff`는 스스로 "명백히 파괴적인 변경을 찾는 최선의 노력 정도"로 범위를 제한하고 많은 기능이 미구현이라 밝히며, `IBM/jsonsubschema`는 개발 초기 단계라고 밝힌다), Protobuf를 쓰면 `bufbuild/buf`의 `buf breaking`이 그 자리를 메운다. **미해소로 남는 것**: 정확한 달러 금액은 조직별 인건비·스키마 변경 빈도·기존 Kafka 보유 여부에 좌우돼 산출할 수 없다. Confluent Cloud의 실제 가격 수치는 공식 패키지 문서가 별도 가격 페이지로 넘겨 확정하지 않았고(스키마 한도만 확인: Essentials 100개, Advanced 20,000개), 완전 오픈소스 대안 레지스트리는 1차 자료 미확인으로 제외했다. 반영 문서: [[schema-and-data-contracts|스키마 및 데이터 계약]].

## Source Contradictions

- 거버넌스 도구의 기능·가격·차단 범위는 2026-07-22 재-ingest에서 공식 Source로 일부 보정했다. 다만 vendor 가격·tier는 수시로 바뀌므로 제품 의사결정 직전 재확인이 필요하다.
- 경쟁 기능 부재 주장은 공개 자료에 기반하므로 신생 및 비공개 기능 조사가 필요하다.
- 벤더 블로그가 인용한 정량 데이터는 원 조사까지 provenance를 확장해야 한다. 역할별 페인포인트 분석의 "품질 좋은 데이터 3%(HBR)", "분석가 시간 40%(Forrester)"도 Mixpanel 블로그가 제3자를 재인용한 secondary 수치다.
- web-agent benchmark는 자율 순회 task success를 평가하지만 tracking-specific event correctness와 element continuity를 직접 평가하지 않는다.
- DataTrue와 Tag Inspector의 세부 기능·가격은 제출된 상용 도구 조사와 기존 secondary Source에는 있으나, 이번 official bundle에서는 claim-level로 확정하지 않았다. 제품 판단에 쓰려면 별도 primary Source 보강이 필요하다.
- Amplitude 공식 문서 안에서도 이벤트 명명 규칙이 Title Case와 snake_case로 엇갈린다(`data-planning-playbook`/`analytics-tracking-practices` vs `event-taxonomy`). 어느 쪽이 최신 공식 권장인지 확인되지 않았다.
- Naver Series 실패 사례([[industry-event-governance-practices|실운영 조직의 이벤트 계측 거버넌스 사례]])는 한 실무자의 단일 저자 연재 블로그로, 독립 검증된 회사 공식 사례가 아니다.
- `SRC-20260724-schema-registry-candidate-comparison`이 인용한 "Confluent 공식 문서가 Avro를 원래 기본 형식으로 부르고 JSON Schema 하위 호환성 규칙을 다소 더 복잡하다고 명시한다"는 claim이 2026-07-27 재확인에서 확인되지 않았다. 재조회한 스키마 진화 문서와 개요 문서에는 그 표현이 없었고, 대신 Protobuf와 JSON Schema도 각자의 호환성 규칙으로 Avro처럼 진화시킬 수 있다는 취지의 서술이 있었다. 문서 판본 변경 가능성이 있어 기존 claim을 삭제하지 않고 [[schema-and-data-contracts|스키마 및 데이터 계약]]의 `모순` 절에 기록했다. 이 claim을 제품 판단에 쓰려면 재확인이 필요하다.

## Product Decisions Pending

- `PD 제안` 초기 ICP와 구매자
- `PD 제안` MVP의 단일 핵심 outcome
- `PD 제안` 기존 tracking plan·tag manager와의 통합 경계
- `PD 제안` 자동 수정 없이 증빙 중심으로 시작할지 여부

## 다음 Research Loop

- 고객 인터뷰: `buyer-and-champion`, `tracking-qa-workflow`, `mvp-outcome-options`의 low-confidence claim을 검증한다.
- Prototype evaluation: `autonomous-traversal-evaluation`의 기준으로 controlled UI-change dataset을 만든다.
- 공식 문서 재확인: 가격·tier·feature gate는 제품 결정 직전 다시 확인한다. DataTrue와 Tag Inspector는 공식 원자료 접근을 별도 루프로 보강한다.
- Toss 사례 조사: `toss.tech` 홈페이지에는 이벤트 트래킹·로깅·거버넌스 관련 아티클이 노출되지 않았다. 특정 아티클을 지목한 검색이나 다른 경로로 Toss의 실제 이벤트 계측 운영 사례를 찾는 후속 조사가 필요하다.
- 고객 인터뷰 intake 절차 정비: 2026-07-22~23 잠재 고객 인터뷰 2건은 참가자 동의 범위와 익명화 방식이 사전에 문서화되지 않은 채 ingest됐다. 향후 인터뷰가 늘어나면 동의 범위 기록, 검증 가능한 원문(녹취·메모) 확보를 intake 표준 절차로 정비해야 한다.

## 해소 기록

- 2026-07-22: `OQ-007`은 부분 해소로 전환했다. 공식 Source가 추가되고 `pricing-and-packaging`, `tracking-governance-platforms`, `research-confidence-map`에 반영됐지만 고객 구매 증거와 최신성 재확인은 남아 있다.
- 2026-07-22: 상용 도구 조사 ingest에서 ObservePoint, Trackingplan, Heap, PostHog, Amplitude Visual Labeling, Mixpanel Autocapture, Google Tag Manager의 공식 문서 보강을 추가했다. `OQ-007`의 공식 Source 범위는 넓어졌지만 DataTrue/Tag Inspector의 세부 claim과 가격·tier 최신성은 남아 있다.
- 2026-07-27: `OQ-016`을 부분 해소로 전환했다. 근거 Source는 `SRC-20260727-schema-registry-tco`(Confluent Schema Registry 문서와 Community License 문서, Confluent Cloud 거버넌스 패키지 문서, Snowplow 라이선스 문서, `bufbuild/buf`·`getsentry/json-schema-diff`·`IBM/jsonsubschema` 공개 저장소)다. 라이선스·구축·운영의 비용 구조는 확정했고 정확한 금액은 조직별이라 열어 두었다. 공식 문서에서 확인되지 않은 가격 수치와 미확인 대안 제품은 제외했다. [[schema-and-data-contracts|스키마 및 데이터 계약]]에 비용 비교 표와 근거를 추가했다.
- 2026-07-27: `OQ-015`를 해소했다. 근거 Source는 `SRC-20260727-ai-analytics-trust-verification`(arXiv 2604.25149, arXiv 2604.15163, Snowflake Cortex Analyst 문서, Databricks AI/BI Genie 문서)다. 결론은 "진실의 원천 그라운딩 + 결정론적 실행 대조"이며, 확률적 자가 검증(다수결·심판 모델)은 합의된 오류 때문에 1차 방어선이 될 수 없다. 핵심 수치가 단일 프리프린트에서 나온다는 조건과 과제 범위 한계를 해소 항목에 함께 남겼다. 벤더 마케팅 주장과 원문 확인에 실패한 서술은 제외했다. 새 페이지 [[ai-analytics-trust|인공지능 분석 결과의 신뢰]]를 만들고 [[behavioral-data-practitioners|행동데이터 운영 실무자]]·[[automation-opportunity|행동데이터 자동화 기회]]의 미결 질문 절을 같은 변경에서 갱신했다.
- 2026-07-27: `OQ-014`를 해소했다. 근거 Source는 `SRC-20260727-behavioral-internal-data-fusion`(Snowplow 개인정보 가명화·배포 형태 문서, RudderStack Profiles 제품 문서, 개인정보보호법 제28조의2·제28조의3)다. 결론은 "원본 개인정보를 내보내지 않고 결정적 가명화 키로 데이터 창고 안에서 붙인다"이며, 정책 갈림길은 결합 주체다. 공식 확인을 얻지 못한 claim 3건(서버사이드 개인정보 제거 전송, 유럽 개인정보보호이사회 결정, 데이터 클린룸·파생값 반출)은 제외했다. 새 페이지 [[behavioral-and-internal-data-fusion|행동데이터와 내부 데이터의 결합]]을 만들고 [[automation-opportunity|행동데이터 자동화 기회]]의 미결 질문 절을 같은 변경에서 갱신했다.
- 2026-07-27: `OQ-012`를 부분 해소로 전환했다. 근거 Source는 `SRC-20260727-ai-instrumentation-agents`(Amplitude 공개 저장소·기술 블로그, PostHog 설치 문서, Segment 자동 계측 문서)다. 경쟁·보완 관계는 확정했고 운영 정확도는 공개 데이터가 없어 열어 두었다. 재조회에서 확인되지 않은 인용 2건("정확한 삽입 위치 출력", "신뢰도 높은 이벤트만 자동 추가")과 개인 블로그의 주관적 체감 수치는 기록하지 않았다. 새 페이지 [[ai-instrumentation-agents|인공지능 계측 에이전트]]를 만들고 [[amplitude-data|Amplitude Data]]·[[automation-opportunity|행동데이터 자동화 기회]]의 미결 질문 절을 같은 변경에서 갱신했다.
- 2026-07-27: `OQ-011`을 해소했다. 근거 Source는 `SRC-20260727-human-approval-queue-bottleneck`(IDC·FireEye 2021 설문 보도, Software Engineering at Google 22장, arXiv 2211.12620)다. 결론은 "자동 통과 기준 + 예외만 사람"이다. 근거가 전부 인접 도메인이라는 한계와 트래킹 특화 처리량 공백을 해소 항목에 함께 남겼다. 1차 출처를 확인할 수 없는 콘텐츠 모더레이션 claim은 제외했다. 새 페이지 [[human-approval-queue-patterns|사람 승인 대기열 패턴]]을 만들고 [[automation-opportunity|행동데이터 자동화 기회]]의 미결 질문 절을 같은 변경에서 갱신했다.
- 2026-07-27: `OQ-010`을 해소했다. 근거 Source는 `SRC-20260727-screen-capture-privacy-practices`(Microsoft Clarity, Amplitude, PostHog, Mixpanel 공식 문서와 유럽 일반개인정보보호법 제5조, 개인정보보호법 제3조·제21조)다. 결론은 "입력창 기본 마스킹 + 사용자 기기 억제"가 업계 기본값이고 보존 기한은 목적이 정한다는 것이다. 재조회에서 확인되지 않은 FullStory·Hotjar·LogRocket 관련 claim은 제외했다. 새 페이지 [[screen-evidence-privacy|화면 증거의 개인정보 보호]]를 만들고 [[element-event-evidence|요소-이벤트 증거 모델]]의 미결 질문 절을 같은 변경에서 갱신했다.
- 2026-07-27: `OQ-009`를 해소했다. 근거 Source는 `SRC-20260727-synthetic-traffic-isolation-practices`(Google Analytics 4, Mixpanel, Amplitude, Twilio Segment, Snowplow, ObservePoint 공식 문서)다. 결론은 "환경 분리 → 접속 정보 필터 → 이벤트 전용 표시"의 다층 방어이며, 삭제형과 태깅형은 데이터 청결도와 되짚기 가능성 사이의 설계 선택이다. 위장 합성 트래픽 대응은 인용 가능한 1차 자료를 확보하지 못해 해소 범위에서 제외했다. 새 페이지 [[synthetic-traffic-isolation|합성 트래픽 격리 관행]]을 만들고 [[autonomous-traversal-evaluation|자율 순회 평가 기준]]의 미결 질문 절을 같은 변경에서 갱신했다.
- 2026-07-24: `OQ-013`을 해소했다. 기존 accepted 페이지([[industry-event-governance-practices]], [[tracking-governance-platforms]], [[avo]], [[amplitude-data]])만으로 답할 수 있는 분석형 질문이라 새 Source 없이 처리했다. 결론은 "부분 이식 가능" — 기계적 강제의 원리는 도구 무관하게 이식되나, 파일명=이벤트명 git 강제 같은 구체 메커니즘은 스키마 정의가 조직 소유 git에 있을 때만 성립하고, 상용 도구 조직은 벤더 내장 거버넌스(Enterprise 등급) 또는 플랜의 git 미러+자체 CI로만 유사 강제를 얻는다. [[industry-event-governance-practices]]의 미결 질문 절에도 반영했다.
