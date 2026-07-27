---
id: SRC-20260727-schema-registry-tco
title: "Schema registry total cost of ownership: Confluent Community License, Snowplow SLULA, and the cost of building compatibility checking yourself"
status: accepted
source_type: documentation
original_url: ""
submitted_by: "내부 책상 조사(desk research) 회차 — URL을 재조회해 대조"
submitted_at: 2026-07-27
retrieved_at: 2026-07-27
issue_url: "https://github.com/ynamroot/tracking-wiki/issues"
language: en
publisher: "Confluent, Snowplow, Buf, Sentry, IBM"
authors: []
published_at: ""
reliability: primary
content_file: ""
content_sha256: ""
supersedes: []
---

# 스키마 레지스트리 총소유비용

## Submitter Note

`OQ-016`(자체 구현 방식에서 검증 로직을 직접 만드는 실제 비용과 기성 레지스트리 대비 총소유비용 비교)를 좁히기 위한 내부 책상 조사 회차의 URL 목록이 입력이다. 조사 노트 자체는 비공개 제품 함의가 섞여 있어 저장하지 않는다.

**제외한 claim 2건**:
1. 조사 노트는 Confluent Cloud Stream Governance의 달러 가격(Essentials 0달러, Advanced 시간당 약 1달러)을 제시했으나, 재조회한 공식 패키지 문서는 가격을 별도 페이지로 넘기고 수치를 담지 않았다. 가격 수치는 제외하고 스키마 수량 한도와 포함 기능만 남겼다.
2. 완전 오픈소스 대안 레지스트리로 Apicurio Registry를 언급했으나 1차 자료를 확인하지 않아 제외했다.

## Research Questions

- 스키마 레지스트리를 직접 만들 때 진짜 비용이 드는 부분은 어디인가?
- 기성 제품의 라이선스와 운영 비용 구조는 어떠한가?
- 스키마 형식 선택이 비용을 얼마나 바꾸는가?

## Provenance

- 원문 확보 방법: 아래 자료를 2026-07-27에 각각 재조회해 인용 문장을 원문과 대조했다.
  - https://docs.confluent.io/platform/current/schema-registry/index.html (Confluent Schema Registry 개요·라이선스) — 확인 완료
  - https://docs.confluent.io/platform/current/schema-registry/fundamentals/index.html (저장 구조) — 확인 완료
  - https://www.confluent.io/confluent-community-license-faq/ (Confluent Community License 자주 묻는 질문) — 확인 완료
  - https://docs.confluent.io/cloud/current/stream-governance/packages.html (Stream Governance 패키지) — 확인 완료
  - https://docs.snowplow.io/docs/licensing/limited-use-license-faq/ (Snowplow Limited Use License 자주 묻는 질문) — 확인 완료
  - https://github.com/bufbuild/buf (Buf, `buf breaking`) — 확인 완료
  - https://github.com/getsentry/json-schema-diff (JSON Schema 차이 비교 도구) — 확인 완료
  - https://github.com/IBM/jsonsubschema (JSON Schema 부분집합 판정 라이브러리) — 확인 완료
- 원문 보존 위치: 저작권상 원문을 복제하지 않고 URL, 재조회일, claim 단위 요약만 보존한다.
- 원문과 record의 차이: 가격 수치와 미확인 대안 제품을 제외했다(위 Submitter Note 참고). 이 record는 기존 `SRC-20260724-schema-registry-candidate-comparison`을 대체하지 않고 비용 축을 보탠다.

## Triage

- 판정: accepted
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-27
- 사유: 벤더 공식 문서와 공개 저장소라 provenance를 재현할 수 있고 `OQ-016` 조사 범위에 직접 해당한다. 기존 Source와 주제가 겹치지만 라이선스·비용 축을 새로 다루므로 중복이 아니다.

## Extracted Content

### 라이선스 — 여기서 가장 크게 갈린다

- **Confluent Schema Registry**: 공식 문서는 "Schema Registry is licensed under the Confluent Community License."라고 적는다. 보안 플러그인과 Schema Linking 같은 일부 기능에는 Enterprise 라이선스가 필요하다. Confluent Community License 자주 묻는 문서는 제한이 하나뿐임을 명시한다 — 금지되는 것은 "Making available any software-as-a-service, platform-as-a-service, infrastructure-as-a-service or other similar online service that competes with Confluent products"이며, "If you are not doing what is excluded, this license change will not affect you."라고 정리한다. 즉 자체 호스팅 상용 운영은 무료다.
- **Snowplow Iglu**: Snowplow Limited Use License Agreement는 "Licensee may exercise the License only for Non-Production Use or Non-Commercial Use."라고 정한다. 상용 운영 배포는 "Not allowed. Requires a commercial license."다. 버전 1.0은 2024년 1월, 1.1은 2024년 12월에 적용됐다. 라이선스 변경 이전의 핵심 파이프라인 구성 요소와 dbt 모델은 Apache 2.0으로 배포됐다.

### 운영 비용 — Confluent는 Kafka 운영을 전제한다

Confluent 공식 문서는 저장 구조를 명시한다 — "Kafka is used as Schema Registry storage backend. The special Kafka topic `<kafkastore.topic>` (default `_schemas`), with a single partition, is used as a highly available write ahead log." 라이선스가 무료여도 Kafka 클러스터를 운영해야 한다는 뜻이다.

관리형 서비스를 쓰면 패키지가 갈린다. Confluent Cloud Stream Governance는 Essentials와 Advanced 두 가지이며, Essentials는 무료 구간에 스키마 100개와 최근 10분치 계보 조회, 서비스 수준 99.5%를 포함하고 데이터 규칙(Data rules)은 포함하지 않는다. Advanced는 스키마 20,000개, 최근 7일치 계보 조회, 서비스 수준 99.99%, 데이터 규칙, 비즈니스 메타데이터, GraphQL 방식 조회를 포함한다.

### 자체 구현 — 진짜 비용은 버전 호환성 검사다

스키마 자체를 검증하는 부분은 성숙한 라이브러리가 많아 비용이 낮다. 비용이 몰리는 곳은 새 버전이 이전 버전과 호환되는지 판정하는 부분이다.

- **JSON Schema를 쓰는 경우**: 공개된 도구가 미성숙하다. `getsentry/json-schema-diff`(Apache 2.0)의 설명은 스스로를 "A work-in-progress tool to diff changes between JSON schemas."라고 소개하고, 사용 범위를 직접 제한한다 — "Use this tool as a best-effort to find obviously breaking changes in CI, but not for much more." 그리고 "A lot of JSON schema features are not implemented and therefore ignored."라고 밝힌다. `IBM/jsonsubschema`(Apache 2.0)는 한 스키마가 다른 스키마의 부분집합인지 판정해 "analysing schema evolution and ensuring that newer schema versions are backward compatible"에 쓸 수 있다고 설명하지만 "still at an early phase of development"라고 적는다.
- **Protobuf를 쓰는 경우**: 기성 도구가 있다. `bufbuild/buf`(Apache 2.0)의 설명은 "`buf breaking` compares the current schema against a previous version and flags source, JSON, or wire-format incompatibilities."라고 적는다.

## Revision Notes

- 2026-07-27: 내부 책상 조사 회차의 URL 목록을 재조회해 Source record를 만들었다. 공식 문서에서 확인되지 않은 가격 수치와 미확인 대안 제품을 제외했다.
