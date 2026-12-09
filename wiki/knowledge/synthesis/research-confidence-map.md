---
title: 연구 신뢰도 지도
type: synthesis
status: current
confidence: medium
created: 2026-07-22
updated: 2026-07-31
sources:
  - SRC-20260721-practitioner-pain-points
  - SRC-20260721-avo-official-data-design
  - SRC-20260721-amplitude-official-data-governance
  - SRC-20260721-segment-protocols-official
  - SRC-20260721-mparticle-data-planning-official
  - SRC-20260721-rudderstack-tracking-plans-official
  - SRC-20260721-snowplow-dbt-data-quality-official
  - SRC-20260721-web-agent-eval-benchmarks
  - SRC-20260722-commercial-tools-survey
  - SRC-20260722-commercial-tools-official-docs
  - SRC-20260722-pain-point-analysis
  - SRC-20260723-prospect-interview-marketing-stack-review
  - SRC-20260722-prospect-interview-behavior-data-fusion
---

# 연구 신뢰도 지도

## 현재 종합

기능·가격·기술 구조는 공식 1차 자료(primary Source)가 보강되어 신뢰도가 올랐다. 이번 자료 반영(ingest)으로 태그 감사, 실트래픽 관찰, 오토캡처, 태그매니저의 공식 기능 경계도 일부 보강됐다. 반면 구매자, 지불 의사, 실제 운영 비용, 요소 지문 정확도는 여전히 신뢰도가 낮다. 즉 “경쟁 지형”은 전보다 선명하지만 “제품이 팔리는 이유”와 “기술이 충분히 정확한가”는 아직 검증 전이다. <sup>[🔗](#source-1)</sup> <sup>[🔗](#source-2)</sup> <sup>[🔗](#source-3)</sup> <sup>[🔗](#source-4)</sup> <sup>[🔗](#source-5)</sup> <sup>[🔗](#source-6)</sup> <sup>[🔗](#source-7)</sup> <sup>[🔗](#source-8)</sup> <sup>[🔗](#source-10)</sup>

## 근거

- Avo, Amplitude, Segment, mParticle, RudderStack, Snowplow/dbt는 공식 자료로 기능 경계가 보강됐다. <sup>[🔗](#source-2)</sup> <sup>[🔗](#source-3)</sup> <sup>[🔗](#source-4)</sup> <sup>[🔗](#source-5)</sup> <sup>[🔗](#source-6)</sup> <sup>[🔗](#source-7)</sup>
- 웹 에이전트 벤치마크(web-agent benchmark)는 평가 재료를 제공하지만, 트래킹 전용 정답 라벨(tracking-specific labels)은 없다. <sup>[🔗](#source-8)</sup>
- 고객의 어려움(pain)을 다룬 자료는 내부에서 정리한 2차 보고서(secondary internal report)이며 고객 인터뷰 원문은 아니다. 다만 역할별 페인포인트 분석이 파손 방치·수동 품질 검사(QA) 부담·무인지 파손을 이름 있는 여러 외부 자료로 독립 재확인해, "문제가 실재하고 일반적"이라는 부분의 신뢰도는 올랐다. 반면 지불 의사와 목표 고객의 실제 운영 비용은 여전히 신뢰도가 낮다. <sup>[🔗](#source-1)</sup> <sup>[🔗](#source-11)</sup>
- 상용 도구 조사는 2차 자료를 종합한 것이지만, ObservePoint, Trackingplan, Heap, PostHog, Amplitude, Mixpanel, GTM의 공식 문서로 주요 분류가 보강됐다. <sup>[🔗](#source-9)</sup> <sup>[🔗](#source-10)</sup>
- 2026-07-22~23 잠재 고객 인터뷰 2건이 처음 ingest됐다. 실제 시장 목소리라는 점에서 의미가 있지만, AI 자동 회의록이고 참가자 동의 범위가 문서화되지 않아 `secondary`로만 분류한다. 구매자·지불 의사의 신뢰도를 `low`에서 올리지는 않는다 — 검증된 원문(녹취·동의 기록)을 갖춘 인터뷰가 더 필요하다. <sup>[🔗](#source-12)</sup> <sup>[🔗](#source-13)</sup>

## 작동 방식

신뢰도는 자료 종류(Source type)와 주장 종류(claim type)를 함께 봐야 한다. 공식 문서는 공급사(vendor) 기능과 가격 주장(pricing claim)에는 강하지만 고객의 어려움과 구매 이유에는 약하다. 내부 종합(internal synthesis)은 시장 공백 가설에는 유용하지만 사실 확정에는 약하다. 벤치마크 자료는 화면 순회 평가(traversal evaluation)에는 강하지만 트래킹 정확성(tracking correctness)에는 그대로 쓸 수 없다.

## 평가 기준

| Claim | 현재 신뢰도 | 다음 증거 |
|---|---|---|
| 경쟁사 기능/가격 | medium-high | 최신 공식 문서 재확인, 공식 접근 실패 제품 보강 |
| 구매자/champion | low | 동의 범위가 기록된 검증 가능한 고객 인터뷰, 구매 사례 (2026-07-23 기준 AI 요약 인터뷰 2건 도착, 미검증) |
| 수동 QA 비용 | low | 업무 시간, incident 기록 |
| 요소 지문 정확도 | low | prototype dataset |
| 배포 전 검증 value | low-medium | UAT와 pilot |
| 시장 규모 | medium (인접 시장 한정) | 조사기관 4곳의 요약값을 원문 대조로 확보. 이 도구군 자체의 규모는 카테고리가 없어 산출 불가 |
| 구매 조직 예산 규모 | low | 유료 구독 자료 또는 고객 인터뷰. 공개 자료는 벤더 매출만 집계한다 |

## 모순

공식 문서가 늘어났다고 제품 가설이 검증된 것은 아니다. 기능 비교와 구매 의사는 별도의 증거 체계다.

## 미결 질문

- `OQ-001`부터 `OQ-005`, `OQ-008`은 여전히 가장 큰 연구 공백이다. 다만 2026-07-31 baseline 범위 결정으로 우선순위 표기가 바뀌었다 — 고객 증거(`OQ-001`·`OQ-003`·`OQ-004`)는 현재 인터뷰 2건을 수용해 이번 baseline을 막지 않는 **이월 가정**이 됐고, 시제품 검증(`OQ-005`·`OQ-008`)은 baseline **범위 밖**으로 옮겨졌다. 어느 쪽도 신뢰도가 올라간 것은 아니므로 아래 표의 `low` 표기는 그대로다. 자세한 내용은 [[open-questions|미결 질문]]의 "Baseline 범위 결정"을 확인한다.
- `OQ-017`(시장 규모·예산 규모)은 2026-07-31에 열려 같은 날 부분 해소됐다. 문헌으로 닿는 쪽은 닫혔다 — 독립된 시장 카테고리가 존재하지 않아 이 도구군의 규모는 인접 시장으로만 간접 추정된다. 남은 것은 구매 조직의 예산 규모이고, 공개 자료가 전부 벤더 매출만 집계해 문헌으로는 더 닿지 않는다.
- `OQ-007`은 일부 해소됐지만 지속적인 최신성 검증과 공식 접근 실패 제품 보강이 필요하다.

## 제품 시사점

다음 조사 회차(research loop)는 공식 문서 추가만 반복하기보다 고객 인터뷰와 시제품 평가(prototype evaluation)에 집중해야 한다. 문서 신뢰도는 높아졌지만 시장 진입(go-to-market) 신뢰도는 아직 낮다.

## 관련 문서

- [[open-questions|미결 질문]] - 남은 질문
- [[buyer-and-champion|구매자와 챔피언(champion) 가설]] - 신뢰도 낮은 영역
- [[autonomous-traversal-evaluation|자율 순회 평가 기준]] - 기술 검증 영역
- [[key-terms|핵심 용어 해설]] - 반복되는 용어 풀이.

## 출처

- <a id="source-1"></a>[[source-practitioner-pain-points|자료 요약: 행동데이터 운영 실무자 페인포인트]] - `SRC-20260721-practitioner-pain-points`
- <a id="source-2"></a>[[source-avo-official-data-design|자료 요약: Avo 공식 문서와 가격]] - `SRC-20260721-avo-official-data-design`
- <a id="source-3"></a>[[source-amplitude-official-data-governance|자료 요약: Amplitude 공식 Data Governance]] - `SRC-20260721-amplitude-official-data-governance`
- <a id="source-4"></a>[[source-segment-protocols-official|자료 요약: Twilio Segment Protocols 공식 문서]] - `SRC-20260721-segment-protocols-official`
- <a id="source-5"></a>[[source-mparticle-data-planning-official|자료 요약: mParticle Data Planning 공식 문서]] - `SRC-20260721-mparticle-data-planning-official`
- <a id="source-6"></a>[[source-rudderstack-tracking-plans-official|자료 요약: RudderStack Tracking Plans 공식 문서]] - `SRC-20260721-rudderstack-tracking-plans-official`
- <a id="source-7"></a>[[source-snowplow-dbt-data-quality-official|자료 요약: Snowplow와 dbt 공식 데이터 품질 문서]] - `SRC-20260721-snowplow-dbt-data-quality-official`
- <a id="source-8"></a>[[source-web-agent-eval-benchmarks|자료 요약: Web Agent Evaluation Benchmarks]] - `SRC-20260721-web-agent-eval-benchmarks`
- <a id="source-9"></a>[[source-commercial-tools-survey|자료 요약: 상용 도구 조사]] - `SRC-20260722-commercial-tools-survey`
- <a id="source-10"></a>[[source-commercial-tools-official-docs|자료 요약: 상용 도구 공식 문서 보강]] - `SRC-20260722-commercial-tools-official-docs`
- <a id="source-11"></a>[[source-pain-point-analysis|자료 요약: 역할별 페인포인트 분석]] - `SRC-20260722-pain-point-analysis`
- <a id="source-12"></a>[[source-prospect-interview-behavior-data-fusion|자료 요약: 잠재 고객 인터뷰 — 행동데이터와 내부 서비스 데이터 결합 요구]] - `SRC-20260722-prospect-interview-behavior-data-fusion`
- <a id="source-13"></a>[[source-prospect-interview-marketing-stack-review|자료 요약: 잠재 고객 인터뷰 — 마케팅·분석 SaaS 스택 현황]] - `SRC-20260723-prospect-interview-marketing-stack-review`
