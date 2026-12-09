---
title: 검증 계층 모델
type: technology
status: current
confidence: high
created: 2026-07-22
updated: 2026-07-31
sources:
  - SRC-20260721-tracking-governance-remaining-tools
  - SRC-20260721-segment-protocols-official
  - SRC-20260721-mparticle-data-planning-official
  - SRC-20260721-rudderstack-tracking-plans-official
  - SRC-20260721-snowplow-dbt-data-quality-official
  - SRC-20260727-screen-capture-privacy-practices
---

# 검증 계층 모델

## 현재 종합

행동데이터 검증은 한 지점에서 끝나는 일이 아니라 여러 계층에서 나눠 일어나는 일이다. 코드 검토와 풀리퀘스트(PR)는 배포 전에 오류를 막는 데 강하다. SDK와 실행 중 검사는 실제 전송 내용에 가깝다. 수집 지점과 데이터 파이프라인 검사는 잘못된 데이터가 아래 단계로 퍼지는 것을 막는다. 데이터 창고와 모델 계약은 분석가가 보는 데이터 모양을 지킨다. 화면 행동 증거는 이 모든 계층보다 앞에서 “이 행동이 아예 수집됐는가”를 확인하는 계층이다. <sup>[🔗](#source-1)</sup> <sup>[🔗](#source-2)</sup> <sup>[🔗](#source-3)</sup> <sup>[🔗](#source-4)</sup> <sup>[🔗](#source-5)</sup>

다만 화면 증거 계층에는 다른 계층에 없는 제약이 하나 더 붙는다. **개인정보 때문에 화면에 보이는 것을 그대로 증거로 쓸 수 없다.** 업계 기본값은 입력창을 가리고 그 억제를 사용자 기기에서 수행하는 것이라, 가려진 내용은 아예 서버에 도달하지 않는다. 즉 이 계층이 못 보는 것은 기술적 한계만이 아니라 설계상 의도적으로 지워진 부분이기도 하다. <sup>[🔗](#source-6)</sup>

## 근거

- Segment Protocols는 데이터가 들어오는 곳에 트래킹 플랜을 적용해 규칙 위반을 만들고, 차단이나 격리 기능을 제공한다. <sup>[🔗](#source-2)</sup>
- mParticle Node SDK는 데이터 플랜과 버전을 가져와 이벤트 묶음을 수집 지점에 도착하기 전에 검증하는 것을 목적으로 한다. <sup>[🔗](#source-3)</sup>
- RudderStack Event Audit API는 들어오는 이벤트와 부가 정보를 트래킹 플랜과 비교한다. <sup>[🔗](#source-4)</sup>
- Snowplow는 수집(collection), 검증(validation), 보강(enrichment), 적재(loading) 실패 단계를 구분한다. <sup>[🔗](#source-5)</sup>
- 인접 도구 Source는 검증 위치를 코드와 풀리퀘스트(PR), 수집 지점, 데이터 파이프라인(pipeline), 데이터 창고(warehouse)로 배열한다. <sup>[🔗](#source-1)</sup>
- 화면을 증거로 남기는 도구 네 곳(Microsoft Clarity, Amplitude Session Replay, PostHog, Mixpanel)이 모두 입력창을 기본으로 가리고, 그 억제를 사용자 기기에서 수행한다. Mixpanel은 비밀번호·전자우편·전화번호 같은 일부 입력 형식을 설정으로도 되돌릴 수 없게 둔다. <sup>[🔗](#source-6)</sup>
- 반대 방향의 사각지대도 있다. Amplitude는 어느 마스킹 수준에서도 HTML 속성값(`value`, `placeholder`, `title` 등)은 가리지 않는다고 명시한다 — 가려졌다고 믿은 값이 속성에 남아 있을 수 있다. <sup>[🔗](#source-6)</sup>
- 보존 기한은 요금제에 따라 30일에서 5년까지 벌어지지만, 규제가 요구하는 것은 특정 일수가 아니라 최소 수집·저장 제한·목적 달성 시 지체 없는 파기라는 원칙이다. 마스킹과 보존 기한 변경은 소급되지 않는다. <sup>[🔗](#source-6)</sup>

## 작동 방식

계층별 질문이 다르다. 코드 생성은 “정의된 이벤트 함수를 올바른 타입으로 호출했나”를 묻는다. 실행 중 검사와 수집 지점 검사는 “도착한 전송 내용이 계획과 맞나”를 묻는다. 데이터 창고 계약은 “분석가가 기대한 데이터 모양이 맞나”를 묻는다. 화면 증거 계층은 “사용자가 수행한 행동에서 기대 이벤트가 실제로 발생했나”를 묻는다.

## 평가 기준

| 계층 | 볼 수 있는 것 | 못 보는 것 |
|---|---|---|
| Code/PR | 코드에서 정해진 함수를 쓰는지, 타입이 맞는지 | 실제 사용자 행동 |
| SDK/runtime | 실행 중 발생한 전송 내용 | 아예 빠진 행동 |
| Ingestion/pipeline | 목적지로 가기 전 잘못된 데이터 | 화면 맥락 |
| Warehouse/model | 분석용 데이터 모양과 최신성 | 배포에서 생긴 원인 |
| UI evidence | 화면 행동과 이벤트의 증거 | 장기 데이터 창고 품질. **가려진 입력값**(사용자 기기에서 억제돼 서버에 도달하지 않음) |

화면 증거 계층만 “못 보는 것”이 두 종류다. 다른 계층은 기술적으로 못 보지만, 이 계층은 **의도적으로 지운 것**이 따로 있다. 설계할 때 이 둘을 구분하지 않으면 "증거가 없다"와 "증거를 남기지 않기로 했다"를 혼동하게 된다. <sup>[🔗](#source-6)</sup>

## 모순

“도착 전(before arrival)”은 전송 내용(payload)이 생성된 뒤 수집기(collector)에 도착하기 전일 수 있다. 제품 문서에서는 사전과 사후를 사용자 행동 기준, 배포 기준, 파이프라인 기준으로 구분해야 한다.

## 미결 질문

- `OQ-002`: 어느 계층에서 가장 빠르게 신뢰를 얻을 수 있는가는 첫 최소기능제품(MVP) 성과 선택과 같은 질문이다.
- `OQ-010` (해소, 2026-07-27): 화면 증거의 개인정보 마스킹과 보존 기한 관행은 무엇인가? → **입력창 기본 마스킹과 사용자 기기 억제**가 업계 기본값이고, 보존 기한은 요금제가 아니라 목적이 정한다. 자세한 내용은 [[screen-evidence-privacy|화면 증거의 개인정보 보호]]를 확인한다.
- 화면 증거 계층(UI evidence layer)의 결과를 기존 거버넌스 위반(governance violation) 형식으로 변환할 수 있는가?

## 제품 시사점

기술 설계는 계층별 출력 계약(output contract)을 명확히 해야 한다. 화면 순회 결과(UI traversal result)를 Segment·RudderStack·mParticle의 플랜 위반, Snowplow의 실패 이벤트 같은 기록, 또는 자체 이슈 중 무엇으로 표현할지 결정해야 한다.

## 관련 문서

- [[collection-and-validation-patterns|행동데이터 수집 및 검증 패턴]] - 패턴 개요
- [[key-terms|핵심 용어 해설]] - 검증 계층 용어 풀이
- [[element-event-evidence|요소-이벤트 증거 모델]] - upstream 검증 계층
- [[screen-evidence-privacy|화면 증거의 개인정보 보호]] - 화면 증거 계층의 마스킹·보존 제약

## 출처

- <a id="source-1"></a>[[source-tracking-governance-remaining-tools|자료 요약: 트래킹 거버넌스 및 인접 도구]] - `SRC-20260721-tracking-governance-remaining-tools`
- <a id="source-2"></a>[[source-segment-protocols-official|자료 요약: Twilio Segment Protocols 공식 문서]] - `SRC-20260721-segment-protocols-official`
- <a id="source-3"></a>[[source-mparticle-data-planning-official|자료 요약: mParticle Data Planning 공식 문서]] - `SRC-20260721-mparticle-data-planning-official`
- <a id="source-4"></a>[[source-rudderstack-tracking-plans-official|자료 요약: RudderStack Tracking Plans 공식 문서]] - `SRC-20260721-rudderstack-tracking-plans-official`
- <a id="source-5"></a>[[source-snowplow-dbt-data-quality-official|자료 요약: Snowplow와 dbt 공식 데이터 품질 문서]] - `SRC-20260721-snowplow-dbt-data-quality-official`
- <a id="source-6"></a>[[source-screen-capture-privacy-practices|자료 요약: 화면 캡처 개인정보 보호 관행]] - `SRC-20260727-screen-capture-privacy-practices`
