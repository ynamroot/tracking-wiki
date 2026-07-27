---
title: Wiki Log
description: Tracking Wiki의 공개 변경 이력
---

# Wiki Log

이 파일은 append-only다. 형식은 `## [YYYY-MM-DD] action | 설명`을 사용한다.

허용 action: `ingest`, `query`, `audit`, `update`, `decision`, `freeze`, `review`.

독자는 이 페이지에서 새 문서, 의미 있는 내용 변경, Open Question 상태 변화, 배포 구조 변경을 확인한다. 최신 변경은 아래쪽에 추가된다.

## [2026-07-21] update | Wiki 운영 골격 생성

Source, Wiki, 제품 및 기술 문서의 스키마와 Agent 권한을 정의했다.

## [2026-07-21] ingest | 페인포인트, 오토캡처, 태그 QA 자료 3건 통합

`SRC-20260721-practitioner-pain-points`, `SRC-20260721-autocapture-tag-managers`, `SRC-20260721-tag-audit-qa-tools`를 ingest했다. 역할별 고객 문제, 수집·검증 기술 패턴, 태그 감사 경쟁 구도를 생성했으며 정량 주장과 경쟁사 비교의 독립 검증 필요성을 기록했다.

## [2026-07-21] update | Source 자동 triage 정책 적용

provenance, 관련성, 접근성, 중복 여부를 통과한 Source를 자동 채택하고 예외만 PO에게 escalation하도록 운영 규칙을 변경했다. 기존 8개 내부 조사 보고서를 `secondary`로 자동 채택했다.

## [2026-07-21] ingest | 거버넌스, schema, 경쟁사 자료 5건 통합

`SRC-20260721-amplitude-data-ampli`, `SRC-20260721-avo`, `SRC-20260721-tracking-governance-four-tools`, `SRC-20260721-tracking-governance-remaining-tools`, `SRC-20260721-schema-data-contracts`를 ingest했다. 거버넌스 경쟁사, schema·data contract 계층, 시장 지형, 자동화 기회 종합을 생성했다.

## [2026-07-21] audit | 초기 ingest 전체 검사

accepted Source 8건과 knowledge page 18건을 검사했다. 구조·index·wikilink 오류는 없으며, 모든 근거가 secondary라는 점과 구매자·MVP outcome·요소 지문 정확도에 대한 1차 검증 부재를 핵심 연구 공백으로 기록했다.

## [2026-07-22] update | Wiki 탐색 구조와 공개 웹 경로 개편

지식 페이지를 `knowledge/problem`, `knowledge/landscape`, `knowledge/technology`, `knowledge/synthesis`로 재배치했다. 사람이 먼저 읽을 순서로 index를 재작성하고 GitHub 시작 안내와 Quartz 기반 공개 사이트 경로를 추가했다. 기존 지식의 의미와 Source 연결은 변경하지 않았다.

## [2026-07-22] update | 본문 Source 인용을 이모지 각주로 개편

공개 Wiki 본문에 반복 노출되던 Source ID를 `🔗` 앵커로 바꾸고, 전체 Source ID와 Source summary 링크를 각 문서 최하단 `출처` 절로 이동했다. Schema, ingest 절차, Wiki Compiler 규칙과 validator도 같은 표기 방식을 따르도록 갱신했다.

## [2026-07-23] ingest | "4.3 참고 링크" 카탈로그 신규 URL 24건 반영

`SRC-20260722-tracking-reference-links`(참고 링크 카탈로그)의 신규 URL 25건 중 24건을 4개 Source로 확보해 ingest했다: `SRC-20260723-amplitude-avo-taxonomy-publishing`(Amplitude taxonomy·거버넌스 문서, Avo Publishing 하류 발행 8종), `SRC-20260723-data-contract-ecosystem`(Bitol 프로젝트 범위, 데이터 컨트랙트 버저닝 관행, Snowplow Iglu 운영), `SRC-20260723-commercial-tools-commentary`(Mixpanel Lexicon, mParticle 연동, RudderStack×Avo, PostHog 경쟁군 비교), `SRC-20260723-industry-event-governance-practices`(GitLab·Wikimedia·Naver Series의 실제 이벤트 정의 강제·실패 사례). Toss(`toss.tech`)는 관련 사례를 찾지 못해 이번 ingest에 포함하지 않았다 — 후속 조사가 필요하다.

신규 페이지 [[industry-event-governance-practices|실운영 조직의 이벤트 계측 거버넌스 사례]]를 만들었고, [[avo|Avo]](Publishing 메커니즘), [[amplitude-data|Amplitude Data]](AI 계측 에이전트, 명명 규칙 모순), [[schema-and-data-contracts|스키마 및 데이터 계약]](데이터 컨트랙트 생태계), [[tracking-governance-platforms|트래킹 거버넌스 플랫폼]](RudderStack×Avo, Mixpanel-mParticle), [[automation-opportunity|행동데이터 자동화 기회]](경쟁 신호, 실제 조직 증거), [[buyer-and-champion|구매자와 챔피언 가설]](Naver Series 실패 사례 연결)를 갱신했다. `OQ-012`, `OQ-013`을 새로 등록했다.

## [2026-07-22] update | GitHub Issue 참여 경로 추가

Wiki 첫 화면과 사이트 footer에 자료 제보 및 조사 질문 Issue 버튼을 추가했다. Issue Form은 저장소 소유자에게 자동 할당되며, GitHub 라벨은 현재 상태 표시용이고 LLM ingest 실행은 아직 별도 runner가 필요하다는 운영 경계를 기록했다.

## [2026-07-22] ingest | accepted Source 15건 전체 재-ingest 및 전문가용 Wiki 확장

accepted Source 15건을 새 ingest quality bar에 맞춰 다시 통합했다. Source summary를 15건으로 확장하고, 지식 페이지를 문제·시장·기술·종합 축의 세부 문서 19건으로 재구성했다. Avo, Amplitude, Segment, mParticle, RudderStack, Snowplow/dbt, web-agent benchmark의 primary Source를 반영해 기능·가격·평가 기준의 신뢰도를 높였고, 구매자·MVP outcome·요소 지문 정확도·고객 비용은 계속 open question으로 유지했다.

## [2026-07-22] update | 용어 해설과 Open Question 동기화 규칙 추가

반복되는 외래어와 전문용어를 설명하는 `key-terms` 문서를 추가하고, index·overview·핵심 기술 문서 일부의 문장을 더 설명적으로 다듬었다. Open Question은 자동 동기화가 아니라 `OQ-NNN` 기반 수동 동기화임을 명시하고, 질문 추가·부분 해소·해소 시 `open-questions.md`, 관련 문서, `log.md`를 함께 갱신하도록 운영 규칙을 보강했다.

## [2026-07-22] update | Wiki log 공개와 독자용 탐색 순서 정렬

`wiki/log.md`를 Quartz 공개 사이트에 포함하고, `wiki/index.md`에 최근 변경 확인 섹션을 추가했다. 공개 탐색 트리는 index의 읽기 흐름에 맞춰 `overview`, `open-questions`, `log`, `knowledge`, `sources` 순서와 knowledge 하위의 문제·시장·기술·종합 순서를 우선하도록 설정했다.

## [2026-07-22] update | 탐색 목록 Home 항목 추가

Quartz가 `wiki/index.md`를 사이트 루트로 처리해 좌측 탐색 목록에는 별도 index 항목이 보이지 않았다. 독자가 현재 위치와 홈 복귀 경로를 바로 알 수 있도록 탐색 목록 최상단에 `Home` 링크를 추가했다.

## [2026-07-22] update | 탐색 목록 Home 렌더링 오류 수정

탐색 목록에 추가한 `Home` 항목이 Explorer 내부 트리 노드와 같은 메서드를 갖지 않아, 브라우저 렌더링 중 전체 좌측 목록이 비는 문제가 있었다. `Home` 항목을 Explorer 트리 순회와 정렬을 통과할 수 있는 노드 형태로 보강했다.

## [2026-07-22] update | 탐색 목록 Home 노드 생성 방식 수정

브라우저에서 실행되는 Explorer callback은 문자열로 직렬화되므로 함수 프로퍼티를 직접 넣은 Home 노드가 다시 렌더링 오류를 만들 수 있었다. Home 항목을 Explorer의 실제 노드 생성자로 만들도록 바꿔, 폴더 페이지에서도 좌측 목록이 유지되게 수정했다.

## [2026-07-22] update | 탐색 목록 Home 정렬 수정

Home 항목이 루트 링크가 아니라 `home` slug로 정렬되어 목록 최상단에 오지 않는 문제가 있었다. Home 노드를 루트 slug로 만들고, Explorer 정렬표의 첫 항목으로 처리되게 수정했다. Quartz emitter가 병렬 출력 중 디렉터리 생성 순서에 따라 실패할 수 있어 공개 사이트 빌드는 `--concurrency 1`로 고정했다.

## [2026-07-22] ingest | 상용 도구 조사 및 공식 문서 보강 반영

`SRC-20260722-commercial-tools-survey`를 ingest하고, `SRC-20260722-commercial-tools-official-docs`를 Research Agent 보강 Source로 추가했다. 새 Source summary `source-commercial-tools-survey`, `source-commercial-tools-official-docs`를 만들고, 시장 지형, 태그 감사 및 QA 도구, 오토캡처와 태그매니저 계층, 요소-이벤트 증거 모델, 행동데이터 자동화 기회, 프로젝트 지식 개요, 연구 신뢰도 지도, 핵심 용어 해설을 갱신했다. `OQ-007`은 더 넓은 공식 Source로 부분 해소했지만 DataTrue/Tag Inspector 세부 claim, 가격·tier 최신성, 고객 구매 증거는 남겨 두었다.

## [2026-07-22] ingest | 용어집과 역할별 페인포인트 분석 통합

`2607_tracking-plan`에서 AI와 함께 정리한 조사 산출물 2건을 intake·ingest했다. `SRC-20260722-tracking-glossary`(7개 축의 기술·벤더 용어집)와 `SRC-20260722-pain-point-analysis`(외부 1차 자료와 내부 실증으로 교차 검증한 역할별 페인포인트)를 secondary로 자동 채택하고 원문을 hash와 함께 `raw/assets`에 보존했다. 두 자료의 근거 원자료는 이미 accepted Source로 추적 가능하다. Source summary `source-tracking-glossary`, `source-pain-point-analysis`를 만들고, 새 지식 페이지 `tracking-terminology`(핵심 용어 해설의 기본 용어를 전제로 한 상세·벤더 용어 사전)를 추가했으며 `key-terms`와 상호 연결했다. `behavioral-data-practitioners`에는 파손의 침묵·수동 QA 부담·무인지 파손이 이름 있는 복수 외부 자료에서 독립 재확인된다는 점과 고통의 사슬(수작업 의존 → 커버리지·품질 제한 → 파손 방치 → 신뢰 상실)을 보강했다. 정량 수치(3% HBR, 40% Forrester)는 벤더 블로그의 secondary 재인용으로 표기했다. `OQ-004`는 문제 일반성이 보강됐으나 타깃 고객의 실제 비용은 미해결이라 열림 상태로 유지했다.

## [2026-07-22] update | 제품 초안 논증 루프 도입

비공개 제품 초안을 Wiki 근거로 반복 검증하는 "제품 초안 논증" 절차를 운영 문서에 정의했다. `OPERATIONS.md`에 6절 "제품 초안 논증"을 추가하고 이후 절을 재번호했으며, `AGENTS.md`에 초안 검토 Agent 역할과 비공개 초안 비밀 유지 규칙, `AGENT_PLAYBOOKS.md`에 해당 플레이북, `PROJECT_CONTEXT.md`에 비공개 제품 초안 소절, `SCHEMA.md`와 이 log에 `review` action을 추가했다. 판정 보고서 템플릿 `templates/draft-review.md`를 만들었다. 초안 원문과 판정 보고서는 이 공개 저장소 밖 비공개 작업 공간에 두고, 저장소에는 일반화된 조사 질문과 검토 기록만 남긴다.

## [2026-07-22] review | 비공개 제품 초안 2회차 검토

비공개 제품 초안 한 건을 현재 Wiki(commit 57fd430)를 근거로 재검토했다. Wiki로 판정할 수 없는 항목을 조사 질문으로 등록했다 — `OQ-009`(운영 환경 자동 순회의 합성 이벤트 식별·격리 관행), `OQ-010`(화면 증거의 개인정보 마스킹·보존 관행), `OQ-011`(자동 발견·초안 생성의 승인 병목 규모)을 신규로 열고, `OQ-005`(오병합 허용 상한)와 `OQ-008`(계층별 발견율 기준)의 범위를 넓혔다. 새 질문은 `autonomous-traversal-evaluation`, `element-event-evidence`, `automation-opportunity`의 미결 질문 절에 미러링했다. 초안 내용은 저장소에 기록하지 않았다.

## [2026-07-22] update | 절 이름 한국어 전환과 가독성 규칙 도입

공개 Wiki 41개 페이지의 영어 절 이름을 한국어로 바꿨다(`Current Synthesis`→`현재 종합`, `Evidence`→`근거`, `Contradictions`→`모순`, `Open Questions`→`미결 질문`, `Product Implications`→`제품 시사점`, `See Also`→`관련 문서`, `Mechanics`→`작동 방식`, `Context`→`배경`, `Evaluation Criteria`→`평가 기준`). Quartz 목차도 한국어로 렌더링된다. 자료 요약 제목 접두사를 `Source Summary:`에서 `자료 요약:`으로 통일했다. 모든 지식 페이지와 자료 요약의 `관련 문서`에 [[key-terms|핵심 용어 해설]] 링크를 넣었다. `SCHEMA.md` 문장 작성 원칙에 비전문가·전문가 이중 독자 정의, 한영 혼용 금지, 약어 첫 등장 풀이, claim 옆 앵커, `status` 운영 규칙, 핵심 논지 단일 canonical 페이지 규칙을 추가하고, `wiki/AGENTS.md`는 이를 참조만 하도록 정리했다. `AGENTS.md`에 Query Agent 역할, `AGENT_PLAYBOOKS.md`에 Query Agent 플레이북과 Wiki Compiler·Auditor의 가독성 점검, `OPERATIONS.md` Ingest Workflow에 가독성 자기 점검 단계와 audit 체크리스트 가독성 항목을 추가했다. `Validate-Wiki.ps1`은 한국어 필수 절(제품 시사점 포함) 검사, key-terms 링크 검사, 미해설 약어·영어 비율 경고를 추가했다. 지식의 의미와 Source 연결은 바꾸지 않았다.

## [2026-07-22] update | 전체 페이지 본문 한영 혼용 제거

공개 Wiki 39개 지식 페이지와 자료 요약의 본문 문장을 비전문가가 읽을 수 있게 다듬었다. 한 문장 안의 한국어·영어 혼용을 없애고, 외래어와 약어를 첫 등장 시 쉬운 한국어로 풀었으며(예: `고객데이터플랫폼(CDP)`, `수집 도구(SDK)`, `품질 검증(QA)`), 문서마다 한 용어를 한 표현으로 통일했다. 제품·기능·벤치마크 이름, 가격, 수치, 표 데이터, 모든 `🔗` 출처 앵커와 위키링크 대상, `OQ`/`SRC` ID는 그대로 두어 주장과 근거의 연결은 바꾸지 않았다. 영어가 남은 세 페이지 제목(`champion`, `workflow`, `Codegen`)을 `챔피언`, `흐름`, `코드 생성`으로 바꾸고 index 표기도 맞췄다. 남은 영어 비율·약어 경고는 대부분 제품 고유명과 첫 등장 원어 병기에서 오는 것으로, 오류가 아니라 검토용 신호다.

## [2026-07-23] ingest | 잠재 고객 인터뷰 2건 최초 반영

`SRC-20260723-prospect-interview-marketing-stack-review`와 `SRC-20260722-prospect-interview-behavior-data-fusion`을 ingest했다. 두 인터뷰 모두 회사명과 식별 가능한 구체 수치(비용, 이용자 규모 등)를 익명화했고, 제출자가 신빙성을 의심한 회의록의 "결정" 단정 문장은 제외했다. `reliability: secondary`로 분류했다 — AI 자동 회의록이고 참가자 동의 범위가 별도 문서화되지 않았기 때문이다. [[behavioral-data-practitioners|행동데이터 운영 실무자]], [[buyer-and-champion|구매자와 챔피언 가설]], [[automation-opportunity|행동데이터 자동화 기회]], [[mvp-outcome-options|MVP outcome 선택지]], [[research-confidence-map|연구 신뢰도 지도]]를 갱신했다. 행동데이터와 내부 서비스 데이터의 결합 분석 요구(`OQ-014` 신규)와 AI 분석 결과 신뢰성 우려(`OQ-015` 신규)를 새 조사 질문으로 열었다. `OQ-001`, `OQ-003`, `OQ-004`는 첫 정황을 얻었지만 표본이 적고 검증되지 않아 열림 상태를 유지했다.

## [2026-07-24] ingest | 스키마 레지스트리 후보 비교 (GitHub Issue #2/#3 통합)

GitHub Issue #2(HTML)와 #3(PDF)로 같은 문서("스키마 레지스트리 후보 검토")가 중복 제출됐다. `SRC-20260724-schema-registry-candidate-comparison` Source 1건으로 통합해 ingest했고, #3은 duplicate 사유로 `source:rejected` 처리했다. 원문 중 내부 티켓 번호, 1인칭 조직 결정 문구("자체 구현을 권고한다"), 제출자 스스로 "개인 설계안, 결정 사항 아님"으로 표시한 레지스트리 연동 자동화 도구 설계(원문 5절)는 PO와 협의해 공개 범위에서 제외했다 — `OPERATIONS.md` §6과 같은 공개 기록 원칙을 적용했다. 남긴 시장·기술 비교와 실운영 사례는 재조회로 사실 확인했으며, 확인되지 않거나 최신 사실과 다른 claim 2건(AWS Glue Schema Registry 언어 지원, Wikimedia 사전 조율 절차)은 제외하고 당근마켓 URL과 Riskified 1차 자료를 보강했다. [[schema-and-data-contracts|스키마 및 데이터 계약]](Iglu SLULA 라이선스, Confluent Avro/JSON Schema 성숙도 차이)와 [[industry-event-governance-practices|실운영 조직의 이벤트 계측 거버넌스 사례]](당근마켓, Riskified 사례 추가)를 갱신했다. `OQ-016`을 새로 열었다.

## [2026-07-24] query | OQ-013(CI 강제 이식성) 해소

기존 accepted 페이지([[industry-event-governance-practices|실운영 조직의 이벤트 계측 거버넌스 사례]], [[tracking-governance-platforms|트래킹 거버넌스 플랫폼]], [[avo|Avo]], [[amplitude-data|Amplitude Data]])만으로 답할 수 있는 분석형 질문이라 새 Source 없이 `OQ-013`을 해소했다. 결론: **부분 이식 가능** — 강제가 일어나는 위치가 자체 카탈로그 조직(조직 소유 git+CI)과 상용 도구 조직(벤더 SaaS 승인 워크플로·서버단 검증)에서 다르다. 기계적 강제·소유권 tier·삭제 보호라는 원리는 이식되나, 파일명=이벤트명 git 강제 같은 구체 메커니즘은 스키마 정의가 조직 소유 git에 있을 때만 성립하고, 상용 도구 조직은 벤더 내장 거버넌스(Enterprise 등급) 또는 플랜의 git 미러+자체 CI로만 유사 강제를 얻는다. `open-questions.md`와 [[industry-event-governance-practices]]의 미결 질문 절을 같은 변경에서 갱신했다. 초안 내용은 저장소에 기록하지 않았다.

## [2026-07-27] ingest | 합성·봇 트래픽 격리 관행 반영 및 OQ-009 해소

`SRC-20260727-synthetic-traffic-isolation-practices`를 ingest했다. Google Analytics 4, Mixpanel, Amplitude, Twilio Segment, Snowplow, ObservePoint의 공식 문서를 2026-07-27에 각각 재조회해 인용 문장을 대조했다. 새 지식 페이지 [[synthetic-traffic-isolation|합성 트래픽 격리 관행]]을 만들고, [[autonomous-traversal-evaluation|자율 순회 평가 기준]]의 미결 질문 절을 같은 변경에서 갱신했다. `OQ-009`를 해소했다 — 결론은 "환경 분리 → 접속 정보 필터 → 이벤트 전용 표시"의 다층 방어이며, 처리 방식은 삭제형(Google Analytics 4 자동 제외, Mixpanel `$ignore` 드롭)과 태깅형(Snowplow `spiders_and_robots` 부가 정보)으로 갈린다. 조사 입력에 있던 측정 업계 무효 트래픽 가이드라인 관련 claim은 원문이 로그인 뒤에 있어 인용 금지 규칙에 따라 전부 제외했고, 그 결과 "정상 사용자처럼 위장한 합성 트래픽" 대응은 해소 범위에 포함하지 않았다. 조사 노트 원문은 비공개 제품 함의가 섞여 있어 저장소에 보존하지 않았다.

## [2026-07-27] ingest | 화면 캡처 개인정보 보호 관행 반영 및 OQ-010 해소

`SRC-20260727-screen-capture-privacy-practices`를 ingest했다. Microsoft Clarity, Amplitude Session Replay, PostHog, Mixpanel의 공식 문서와 유럽 일반개인정보보호법 제5조, 개인정보보호법 제3조·제21조를 2026-07-27에 재조회해 대조했다. 새 지식 페이지 [[screen-evidence-privacy|화면 증거의 개인정보 보호]]를 만들고, [[element-event-evidence|요소-이벤트 증거 모델]]의 미결 질문 절을 같은 변경에서 갱신했다. `OQ-010`을 해소했다 — 업계 기본값은 "입력창 기본 마스킹 + 사용자 기기 억제"이고, 보존 기한은 요금제에 따라 30일~5년으로 벌어지지만 규제가 요구하는 것은 최소 수집·저장 제한·목적 달성 시 지체 없는 파기라는 원칙이다. Amplitude가 스스로 밝힌 "HTML 속성값은 어느 마스킹 수준에서도 가리지 않는다"는 예외를 사각지대로 기록했다. 조사 입력에 있던 FullStory·Hotjar·LogRocket의 마스킹 기본값과 세 도구의 보존 기한은 재조회에서 1차 자료로 확인되지 않아 저신뢰 표기 대신 전부 제외했다.

## [2026-07-27] ingest | 사람 승인 대기열 병목 사례 반영 및 OQ-011 해소

`SRC-20260727-human-approval-queue-bottleneck`을 ingest했다. IDC·FireEye 2021 설문 보도(미국 보안관제센터 300명·관리형 보안 서비스 제공자 50곳), Software Engineering at Google 22장, arXiv 2211.12620(임계 기반 자동 라벨링)을 2026-07-27에 재조회해 인용 문장과 논문 식별자를 대조했다. 새 지식 페이지 [[human-approval-queue-patterns|사람 승인 대기열 패턴]]을 만들고, [[automation-opportunity|행동데이터 자동화 기회]]의 미결 질문 절을 같은 변경에서 갱신했다. `OQ-011`을 해소했다 — 결론은 "대기열이 차면 사람은 무시하기 시작하고, 해법은 자동 통과 기준을 만들어 사람에게 예외만 보내는 것"이다. **근거가 전부 트래킹 도메인 밖**이라는 한계와, 트래킹 특화 처리량 수치·승인 한 건의 판단 부담·자동 제안의 오탐 비율 세 가지 공백을 해소 항목에 명시했다. 1차 출처를 확인할 수 없는 콘텐츠 모더레이션 관련 claim은 제외했다.

## [2026-07-27] ingest | 인공지능 계측 에이전트 비교 반영 및 OQ-012 부분 해소

`SRC-20260727-ai-instrumentation-agents`를 ingest했다. Amplitude 공개 저장소(스킬 구성)와 기술 블로그(2026-03-27, PR 에이전트), PostHog 설치 문서, Segment 자동 계측 문서를 2026-07-27에 재조회해 대조했다. 새 지식 페이지 [[ai-instrumentation-agents|인공지능 계측 에이전트]]를 만들고, [[amplitude-data|Amplitude Data]]와 [[automation-opportunity|행동데이터 자동화 기회]]의 미결 질문 절, [[source-amplitude-avo-taxonomy-publishing|Amplitude taxonomy·Avo Publishing 자료 요약]]의 미결 질문 절을 같은 변경에서 갱신했다. `OQ-012`를 부분 해소로 전환했다 — 경쟁·보완 관계는 확정됐다(Amplitude 기능은 저장소 코드와 코드 변경분을 읽으므로 변경분이 없는 이미 배포된 화면의 누락은 구조적으로 볼 수 없고, 겹치는 지점은 이벤트 후보 발견 단계뿐이다). 운영 정확도는 공식·독립 어디에도 공개 수치가 없어 미해소로 남겼다. 재조회에서 확인되지 않은 인용 2건("코드에 넣을 정확한 삽입 위치 출력", "신뢰도 높은 이벤트만 자동 추가")과 개인 블로그의 주관적 체감 수치는 기록하지 않았다.

## [2026-07-27] ingest | 행동데이터·내부 서비스 데이터 결합 방법 반영 및 OQ-014 해소

`SRC-20260727-behavioral-internal-data-fusion`을 ingest했다. Snowplow 개인정보 가명화 기능 문서와 배포 형태 문서, RudderStack Profiles 제품 문서, 개인정보보호법 제28조의2·제28조의3을 2026-07-27에 재조회해 대조했다. 새 지식 페이지 [[behavioral-and-internal-data-fusion|행동데이터와 내부 데이터의 결합]]을 만들고, [[automation-opportunity|행동데이터 자동화 기회]]의 미결 질문 절과 [[source-prospect-interview-behavior-data-fusion|잠재 고객 인터뷰 자료 요약]]의 미결 질문 절을 같은 변경에서 갱신했다. `OQ-014`를 해소했다 — 기술적 답은 "결합할 원본 개인정보를 밖으로 내보내지 않는다"(수집 단계 결정적 가명화 + 데이터 창고 내 신원 해석 + 필요 시 고객 클라우드 내 파이프라인 배치)이고, 정책 갈림길은 결합 주체다(제28조의3은 서로 다른 개인정보처리자 간 결합만 지정 전문기관 수행·반출 승인 대상으로 삼는다). 공식 확인을 얻지 못한 claim 3건(서버사이드 개인정보 제거 전송, 유럽 개인정보보호이사회 구속 결정 3/2022, 데이터 클린룸·파생값 반출)은 제외했고, 소금값 보관 위치가 재식별 위험을 좌우한다는 점은 1차 자료 부재로 공백으로 남겼다.

## [2026-07-27] ingest | 인공지능 분석 결과 교차 검증 방법 반영 및 OQ-015 해소

`SRC-20260727-ai-analytics-trust-verification`을 ingest했다. arXiv 2604.25149(시맨틱 레이어 그라운딩의 정확도 효과), arXiv 2604.15163(실행 기반 검증과 합의된 할루시네이션), Snowflake Cortex Analyst 문서, Databricks AI/BI Genie 문서를 2026-07-27에 재조회해 논문 식별자와 인용 문장을 대조했다. 새 지식 페이지 [[ai-analytics-trust|인공지능 분석 결과의 신뢰]]를 만들고, [[behavioral-data-practitioners|행동데이터 운영 실무자]]와 [[automation-opportunity|행동데이터 자동화 기회]]의 미결 질문 절, [[source-prospect-interview-marketing-stack-review|잠재 고객 인터뷰 자료 요약]]의 미결 질문 절을 같은 변경에서 갱신했다. `OQ-015`를 해소했다 — 1차 방어선은 "진실의 원천 그라운딩 + 결정론적 실행 대조"이고, 자기일관성 검사와 심판 모델 방식은 "할루시네이션에 대한 합의"라는 체계적 편향 때문에 1차 방어선이 될 수 없다. 핵심 정량 수치(정확도 17~23%포인트 상승)가 2026-04 공개된 단일 프리프린트에서 나왔고 두 논문 모두 자연어→질의문 변환 과제라는 조건을 해소 항목에 명시했다. 벤더의 무오류 주장과 원문 확인에 실패한 서술 3건은 제외했다.

## [2026-07-27] ingest | 스키마 레지스트리 총소유비용 반영 및 OQ-016 부분 해소

`SRC-20260727-schema-registry-tco`를 ingest했다. Confluent Schema Registry 개요·저장 구조 문서, Confluent Community License 자주 묻는 문서, Confluent Cloud Stream Governance 패키지 문서, Snowplow Limited Use License 자주 묻는 문서, 그리고 `bufbuild/buf`·`getsentry/json-schema-diff`·`IBM/jsonsubschema` 공개 저장소를 2026-07-27에 재조회해 대조했다. [[schema-and-data-contracts|스키마 및 데이터 계약]]에 라이선스·구축·운영 비용 비교 표와 근거를 추가하고, [[source-schema-registry-candidate-comparison|스키마 레지스트리 후보 비교 자료 요약]]의 미결 질문 절을 같은 변경에서 갱신했다. `OQ-016`을 부분 해소로 전환했다 — 비용 구조는 확정됐다(Confluent는 자체 호스팅 상용 운영이 라이선스상 무료지만 Kafka 운영이 전제되고, Iglu는 상용 운영에 상업 라이선스가 필요하며, 자체 구현은 버전 호환성 검사에 비용이 몰리는데 JSON Schema용 공개 도구가 미성숙한 반면 Protobuf는 `buf breaking`이 그 자리를 메운다). 정확한 달러 금액은 조직별 인건비·변경 빈도·기존 Kafka 보유 여부에 좌우돼 미해소로 남겼다. 공식 문서에서 확인되지 않은 Confluent Cloud 가격 수치와 1차 자료 미확인 대안 레지스트리는 제외했다. 이번 조사로 스키마 레지스트리 영역의 라이선스·요금 구간 최신성이 보강됐으나, `OQ-007`(공식 Source 확장)의 남은 항목은 이번 범위가 아니므로 상태를 바꾸지 않았다.

## [2026-07-27] audit | Confluent 문서 인용 1건의 재확인 불일치 기록

`OQ-016` 조사 중 Confluent 공식 문서를 재조회하다가, 기존 `SRC-20260724-schema-registry-candidate-comparison`이 인용한 "Avro를 원래 기본 형식으로 부르고 JSON Schema 하위 호환성 규칙을 다소 더 복잡하다고 명시한다"는 claim이 현재 문서(스키마 진화, 개요)에서 확인되지 않았다. 문서 판본이 바뀌었을 가능성이 있어 기존 claim을 삭제하지 않고 [[schema-and-data-contracts|스키마 및 데이터 계약]]의 `모순` 절과 [[open-questions|미결 질문]]의 Source Contradictions에 불일치를 기록했다. 형식 간 성숙도 차이라는 결론 자체는 자체 구현 쪽 도구 성숙도 근거로도 유지된다.
