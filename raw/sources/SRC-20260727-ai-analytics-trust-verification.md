---
id: SRC-20260727-ai-analytics-trust-verification
title: "Cross-verifying AI analytics output: semantic-layer grounding, execution-based verification, and the limits of self-consistency"
status: accepted
source_type: paper
original_url: ""
submitted_by: "내부 책상 조사(desk research) 회차 — 논문 ID·URL을 재조회해 대조"
submitted_at: 2026-07-27
retrieved_at: 2026-07-27
issue_url: "https://github.com/ynamroot/tracking-wiki/issues"
language: en
publisher: "arXiv, Snowflake, Databricks"
authors: []
published_at: ""
reliability: primary
content_file: ""
content_sha256: ""
supersedes: []
---

# 인공지능 분석 결과의 교차 검증

## Submitter Note

`OQ-015`(인공지능 분석 결과의 신뢰성 문제에 업계가 쓰는 자동 교차 검증 방법)를 닫기 위한 내부 책상 조사 회차의 논문 ID·URL 목록이 입력이다. 조사 노트 자체는 비공개 제품 함의가 섞여 있어 저장하지 않는다.

**제외한 claim 4건**:
1. ThoughtSpot의 "100% 정확·할루시네이션 없음" 주장은 벤더 마케팅이며 독립 검증이 아니라고 조사 노트 스스로 표시했다. 기록하지 않는다.
2. Tableau Pulse가 인사이트를 자체 통계 모델로 계산하고 대규모 언어 모델은 요약만 한다는 서술은 제시된 문서 주소가 존재하지 않아 확인하지 못했다. 제외했다.
3. Amplitude 인공지능 도우미의 추적성 관련 서술도 제시된 문서 주소가 존재하지 않아 확인하지 못했다. 제외했다.
4. Databricks Genie가 생성한 질의문을 사용자에게 노출해 검증하게 한다는 서술은 재조회한 문서에서 확인되지 않아 제외했다. 확인된 것은 Unity Catalog 기반 그라운딩뿐이다.

**신뢰도 표시**: 핵심 정량 근거인 "정확도 +17~23%p"는 2026년 4월 공개된 단일 프리프린트(동료 심사 전)에서 나온 수치다. 반영 문서에 이 조건을 함께 적어야 한다.

## Research Questions

- 인공지능이 만든 분석 결과가 맞는지 자동으로 확인하는 방법은 무엇인가?
- 여러 모델의 다수결은 왜 충분하지 않은가?
- 상용 도구는 무엇에 근거를 대는가?

## Provenance

- 원문 확보 방법: 아래 자료를 2026-07-27에 각각 재조회해 논문 식별자와 인용 문장을 대조했다.
  - arXiv 2604.25149, "Semantic Layers for Reliable LLM-Powered Data Analytics: A Paired Benchmark of Accuracy and Hallucination Across Three Frontier Models" (Michael Rumiantsau, Ivan Fokeev, 2026-04-28) — 확인 완료
  - arXiv 2604.15163, "DPC: Training-Free Text-to-SQL Candidate Selection via Dual-Paradigm Consistency" (Boyan Li 외, 2026-04-16 최초 공개, 2026-04-17 개정) — 확인 완료
  - https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst (Snowflake Cortex Analyst) — 확인 완료
  - https://docs.databricks.com/aws/en/genie/ (Databricks AI/BI Genie) — 확인 완료
- 원문 보존 위치: 저작권상 원문을 복제하지 않고 논문 식별자, URL, 재조회일, claim 단위 요약만 보존한다.
- 원문과 record의 차이: 확인되지 않았거나 벤더 마케팅인 claim 4건을 제외했다(위 Submitter Note 참고).

## Triage

- 판정: accepted
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-27
- 사유: 논문 2건은 식별자와 초록 문장이 확인됐고 벤더 문서 2건은 공식 문서다. `OQ-015` 조사 범위에 직접 해당한다. 정량 수치가 단일 프리프린트에서 나온다는 한계는 record와 반영 문서에 명시한다.

## Extracted Content

### 진실의 원천에 근거를 대면 정확도가 오른다 — 시맨틱 레이어 그라운딩

arXiv 2604.25149는 원시 스키마만 주는 대신 검증된 비즈니스 정의 문서를 함께 주는 조건을 비교했다. 초록은 "Adding the document improves accuracy by +17 to +23 percentage points across all three models."라고 적는다. 세 개 최신 모델 전부에서 같은 방향이었다.

### 스스로는 맞는지 판단할 수 없다 — 실행 기반 검증

arXiv 2604.15163은 생성된 질의문을 실제로 실행해 대조하는 방식을 제안하며, 그 근거로 대규모 언어 모델의 한계를 적는다 — "they fundamentally lack the capability to self-evaluate correctness without an execution oracle." 제안 방식 자체는 다른 계산 방식과 대조하는 것이다 — "a SOLVER agent then verifies the SQL candidates by cross-referencing their execution against a parallel Python/Pandas solution."

### 다수결은 편향을 못 걸러 낸다

같은 논문은 기존 방식의 한계를 명시한다 — "existing methods--such as Self-Consistency or LLM-as-a-Judge--remain hampered by systematic bias (consensus on hallucinations)." 여러 후보가 같은 틀린 답에 합의하는 경우를 걸러 내지 못한다는 뜻이다.

### 상용 도구도 같은 방향을 택했다

- **Snowflake Cortex Analyst**: 원시 스키마만으로는 부족하다고 명시한다 — "Generic AI solutions often struggle with text-to-SQL conversions when given only a database schema, as schemas lack critical knowledge like business process definitions and metrics handling." 이를 메우는 수단으로 의미 모델(설명·동의어·자료형 같은 풍부한 메타데이터, 올바른 집계 공식을 담은 지표 정의)과 검증된 질의문 저장소(질문과 그에 대한 확인된 답 질의문 예시)를 제시한다.
- **Databricks AI/BI Genie**: "Every answer is grounded in your organization's data and governed through Unity Catalog."

## Revision Notes

- 2026-07-27: 내부 책상 조사 회차의 논문 ID·URL을 재조회해 Source record를 만들었다. 확인되지 않았거나 벤더 마케팅인 claim 4건을 제외했고, 핵심 정량 수치가 단일 프리프린트에서 나온다는 한계를 명시했다.
