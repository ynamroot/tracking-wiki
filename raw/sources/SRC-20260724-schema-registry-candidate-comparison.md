---
id: SRC-20260724-schema-registry-candidate-comparison
title: "Schema registry candidate comparison: Iglu Server, Confluent Schema Registry, self-hosted (Git-as-registry)"
status: accepted
source_type: report
original_url: ""
submitted_by: "RHOHEEJAE (GitHub Issue #2, #3)"
submitted_at: 2026-07-24
retrieved_at: 2026-07-24
issue_url: "https://github.com/ynamroot/tracking-wiki/issues/2"
language: ko
publisher: ""
authors: []
published_at: ""
reliability: secondary
content_file: ""
content_sha256: ""
supersedes: []
---

# 스키마 레지스트리 후보 비교: Iglu Server, Confluent Schema Registry, 자체 구현(Git-as-registry)

## Submitter Note

GitHub Issue #2(HTML 붙여넣기)와 #3(PDF 첨부)로 같은 문서가 두 번 제출됐다 — 동일한 제목("스키마 레지스트리 후보 검토"), 동일한 절 구성, 동일한 본문. `OPERATIONS.md` §2의 exact-duplicate 규칙에 따라 Source 1건으로만 처리하고 #3은 중복으로 표시한다.

**공개 범위 조정**: 원문에는 내부 티켓 번호(`DU-709`), 1인칭 조직 결정 문구("자체 구현을 권고한다" 등 ADR 입력용 권고), 그리고 제출자가 스스로 "개인 설계안, 결정 사항 아님"이라 표시한 레지스트리 연동 자동화 도구 설계(원문 5절)가 포함돼 있었다. PO(ynamroot)와 협의해 이 세 부분은 이번 ingest에서 제외했다 — `OPERATIONS.md` §6의 공개 기록 규칙(시장·기술 사실만 기록, "우리 제품은 X 한다" 문장 배제, 미공개 제품 설계 노출 금지)과 같은 원칙을 적용했다. 제출자의 "공개돼도 됨" 체크는 저작권·재배포 동의이며 제품 비공개 판단을 대신하지 않는다는 점을 근거로 삼았다. 남긴 부분은 스키마 레지스트리 3종(Iglu Server, Confluent Schema Registry, 자체 구현)의 기능·라이선스 비교와 4개 조직의 실제 운영 사례뿐이며, 이는 시장·기술에 대한 객관적 조사로 이 Wiki의 범위에 정확히 해당한다.

**사실 확인**: 원문의 핵심 claim을 공식 문서와 원문 자체를 다시 조회해 대조했다. SLULA 라이선스 제한과 당근마켓 사례는 그대로 확인됐다. AWS Glue Schema Registry의 "Java·C#뿐이라 웹/앱에서 사용 불가"라는 원문 서술은 2025년 11월 C# 지원이 추가되고 Python 라이브러리도 있어 정확하지 않아 이번 record에는 반영하지 않았다. Riskified 사례는 원문 서술보다 원문(Medium) 자체에 더 구체적인 근거가 있어 원문을 직접 인용했다. Wikimedia의 "파괴적 변경 시 사전 조율 필요"라는 원문 서술은 재조회한 1차 자료(diff.wikimedia.org)에서 명시적으로 확인되지 않아 이번 record에는 반영하지 않았다.

## Research Questions

- 이벤트 스키마 레지스트리를 자체 구현할지, Iglu Server나 Confluent Schema Registry 같은 기성 제품을 쓸지 판단할 때 어떤 기준이 갈림길이 되는가?
- 실제 조직들은 스키마 레지스트리를 어떤 방식으로 운영하는가?

## Provenance

- 원문 확보 방법: GitHub Issue #2(HTML 붙여넣기)와 #3(PDF 첨부, 동일 문서)으로 제출됨. 원문이 인용한 개별 URL은 웹에서 재조회해 대조했다.
- 원문의 출처 목록:
  - https://docs.snowplow.io/docs/api-reference/iglu/ (Iglu 소개)
  - https://docs.snowplow.io/docs/api-reference/iglu/igluctl-2/ (Igluctl)
  - https://docs.snowplow.io/docs/fundamentals/schemas/versioning/ (SchemaVer)
  - https://docs.snowplow.io/docs/licensing/limited-use-license-faq/ (SLULA FAQ) — 재확인 완료
  - https://snowplow.io/blog/introducing-snowplow-limited-use-license (SLULA 공지, 2024-01)
  - https://docs.confluent.io/platform/current/schema-registry/index.html (Schema Registry Overview)
  - https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html (Schema Evolution)
  - https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/index.html — 재확인 완료
  - https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-schema-registry-api.html (Glue Schema Registry) — 재확인 결과 원문 claim 미반영(위 Submitter Note 참고)
  - https://diff.wikimedia.org/2020/09/17/wikimedias-event-data-platform-json-event-schemas/ (Wikimedia Event Data Platform, 2020-09) — 재확인 완료. 원문 URL(techblog.wikimedia.org)이 이 주소로 리다이렉트됨.
  - https://docs.gitlab.com/development/internal_analytics/internal_event_instrumentation/event_definition_guide/ (GitLab Event definition guide) — 기존 `SRC-20260723-industry-event-governance-practices`와 중복 인용
  - https://medium.com/riskified-technology/streaming-as-a-service-from-ksqldb-to-flink-6700e4ff3b7b (Riskified — ksqlDB to Flink, 2025-05) — 재확인 완료
  - https://medium.com/daangn/당근의-사용자-행동-로그-관리-플랫폼-이벤트센터-개발기-e3c240945882 (당근 테크 블로그, Suyeon Kang) — 원문에는 URL 없이 "제목으로 검색"이라고만 적혀 있어 직접 검색해 확인함
- 원문 보존 위치: URL과 재확인 결과를 기록한다. 저작권상 원문 전체를 로컬 복제하지 않는다.
- 원문과 record의 차이: 내부 티켓 번호, 1인칭 조직 결정 문구, 미공개 제품 설계(5절)를 제외했다. AWS Glue 관련 claim 1건과 Wikimedia 사전 조율 claim 1건은 재확인에서 확인되지 않아 제외했다. 당근마켓 URL은 원문에 없어 직접 확인해 보강했다. Riskified 사례는 원문 대신 1차 자료를 직접 인용해 더 구체화했다.

## Triage

- 판정: accepted
- 판정자: LLM auto-triage policy-v1 (2026-07-24 대화 중 PO와 공개 범위 합의)
- 판정일: 2026-07-24
- 사유: Issue #2/#3은 동일 문서의 중복 제출이라 Source 1건으로 통합한다(#3은 `source:rejected`로 duplicate 표시). 원문 중 시장·기술 비교와 실운영 사례는 공개 가능한 객관적 조사이며 기존 accepted Source와 exact duplicate가 아니다. 내부 결정·미공개 설계 부분은 `OPERATIONS.md` §6 원칙에 따라 제외했다(위 Submitter Note 참고). 재확인 과정에서 부정확하거나 확인되지 않은 claim은 제외했다(위 Provenance 참고).

## Extracted Content

### 레지스트리 3종 비교 (라이선스가 가장 큰 변수)

- **Iglu Server**(Snowplow): JSON Schema 전용 설계, 등록·조회·검증 REST API와 배포용 명령줄 도구(igluctl) 제공, 버전 순서를 건너뛴 등록을 거부하는 SchemaVer 버저닝을 기본 내장한다 — 기능만 보면 비교 대상 중 가장 완결적이다. 다만 2024년 1월부터 Snowplow Limited Use License Agreement(SLULA)가 적용돼, 최신 버전은 테스트·학술·연구 목적에만 무료로 쓸 수 있고 상용(production) 환경에는 상업 라이선스 계약이 필요하다.
- **Confluent Schema Registry**: 등록·조회·호환성 검사 REST API를 제공하고, 새 버전 등록 시 기존 버전과의 호환성 검사(기본: 이전 데이터를 새 스키마로 읽을 수 있는지)를 강제한다. Avro·Protobuf·JSON Schema를 모두 지원하지만, Avro가 "원래 기본 형식(the original default format)"으로 먼저 설계됐고 JSON Schema의 하위 호환성 규칙은 "다소 더 복잡해 별도의 심화 절에서 다룬다"고 공식 문서가 명시한다 — Protobuf만 스키마 참조를 자동 등록하는 등 형식 간 성숙도 차이가 남아 있다. 스키마 데이터를 Kafka에 저장하는 구조라 Kafka 운영이 전제된다.
- **자체 구현(Git-as-registry)**: 별도 레지스트리 서버 없이 Git 저장소를 스키마의 공식 저장소로 삼고, 파일 배포와 조회 API 같은 최소 기능만 직접 만드는 방식이다. 등록용 API가 없어 코드 리뷰를 건너뛴 등록이 구조적으로 불가능하다는 장점이 있는 대신, 검증 규칙·버전 호환성 검사·조회 API를 직접 개발해야 한다.

### 실제 운영 사례

- **Wikimedia**: Git 저장소를 스키마 공식 저장소로 쓰고, EventGate라는 HTTP→Kafka 프록시가 이벤트를 Kafka에 싣기 전에 `$schema`로 대조 검증한다. 같은 major 버전 안의 스키마는 서로 완전히 호환돼야 하며, 완전 호환으로 인정되는 유일한 변경은 선택적 필드 추가뿐이다 — 이 규칙은 `jsonschema-tools` 도구가 강제한다.
- **GitLab**: 이벤트 1개당 YAML 파일 1개를 저장소에 두고, 정의 파일 자체가 규칙에 맞는지 검증하며, 폐기된 이벤트는 별도 폴더로 옮겨 이력을 보존한다 — 자체 구현 중 가장 단순한 형태로, 코드 리뷰가 곧 승인 절차다.
- **당근마켓 이벤트센터**: 이벤트를 이벤트센터에 정의하면 명령줄 도구(CLI)가 여러 플랫폼에 맞는 타입 안전(type-safe) 코드를 자동 생성해, 컴파일 시점에 필드 누락이나 타입 실수를 미리 잡는다. 자신의 ID로 검색하면 방금 발생한 이벤트를 준실시간으로 조회하거나 특정 기간 이벤트를 확인할 수 있어, 이벤트가 제대로 수집되고 파라미터가 의도대로 들어갔는지 바로 확인할 수 있다.
- **Riskified**: 원래 Confluent ksqlDB로 스트리밍 파이프라인을 만들었으나, ksqlDB가 하류(sink) 스키마를 자동 생성해 소비자용 스키마를 직접 정의할 수 없게 만들었고, Confluent의 topic 명명 규칙이 자사 내부 규칙과 충돌해 명명 요건을 맞추려 스키마를 중복 생성해야 했다. 또한 enum 필드가 문자열로, double 값이 float로 다운캐스트되는 등 데이터 타입이 개발자 통제 없이 자동으로 바뀌었고, 중첩 구조에 새 필드를 추가하면 역직렬화 오류가 나는 등 동적 스키마 진화를 지원하지 않아 스키마를 바꾸려면 쿼리를 수동으로 내렸다 다시 만들어야 했다. 이 문제들 때문에 Apache Flink로 옮겨, source와 sink 양쪽에 데이터 계약(data contract)을 명시적으로 정의하는 구조로 재구축했다.

## Revision Notes

- 2026-07-24: GitHub Issue #2/#3(중복 제출)을 통합해 Source record를 생성했다. PO와 협의해 내부 티켓 번호·조직 결정 문구·미공개 제품 설계(원문 5절)를 제외하고, 개별 claim을 원문 재조회로 사실 확인해 부정확하거나 미확인 claim 2건을 제외했다. 당근마켓 URL을 직접 확인해 보강했다.
