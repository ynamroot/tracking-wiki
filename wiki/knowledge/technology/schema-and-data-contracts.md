---
title: 스키마 및 데이터 계약
type: technology
status: current
confidence: high
created: 2026-07-21
updated: 2026-07-27
sources:
  - SRC-20260721-schema-data-contracts
  - SRC-20260721-snowplow-dbt-data-quality-official
  - SRC-20260723-data-contract-ecosystem
  - SRC-20260724-schema-registry-candidate-comparison
  - SRC-20260727-schema-registry-tco
---

# 스키마 및 데이터 계약

## 현재 종합

스키마와 데이터 계약은 행동데이터 품질을 지키는 하류 안전망이다. Snowplow는 파이프라인 실패를 유형별로 나눈 분류 체계(pipeline failure taxonomy)와 실패 이벤트(failed event) 격리를 제공하고, dbt 계약(dbt contract)은 데이터 모델이 내놓는 결과 형태(model output shape)를 빌드(build) 시점에 강제한다. Bitol 프로젝트는 ODCS(Open Data Contract Standard) 스펙 하나가 아니라 릴리스 이력이 있는 저장소와 데이터 제품 표준(ODPS)까지 아우르는 더 넓은 표준화 프로젝트다. 하지만 이 모두 화면 요소가 빠졌거나 사용자 행동(user action)이 이벤트로 연결되지 않은 문제를 직접 보지는 못한다. <sup>[🔗](#source-1)</sup> <sup>[🔗](#source-2)</sup> <sup>[🔗](#source-3)</sup>

## 근거

- Snowplow 실패 이벤트(failed events)는 파이프라인 처리 중 생긴 문제를 폭넓게 담으며, 실패 단계를 수집(collection), 검증(validation), 보강(enrichment), 적재(loading)로 구분한다. <sup>[🔗](#source-2)</sup>
- 흔한 검증·보강 실패는 데이터 창고나 데이터 레이크(lake)의 별도 테이블로 계속 실어 나를 수 있다. <sup>[🔗](#source-2)</sup>
- 재처리 복구(replay recovery)는 복잡하고 모든 경우에 가능하지 않다. <sup>[🔗](#source-2)</sup>
- dbt 모델 계약(model contract)은 내놓을 데이터셋의 형태를 정의하고, 맞지 않으면 모델 빌드가 되지 않는다. <sup>[🔗](#source-2)</sup>
- 내부 Source는 데이터 창고 관찰(warehouse observability)만으로는 화면 계측 누락을 직접 알기 어렵다고 정리한다. <sup>[🔗](#source-1)</sup>
- Bitol은 ODCS(YAML 기반, 버전 관리·강제용) 외에 Open Data Product Standard(ODPS, v1.0.0)도 함께 유지하며, ODCS 스펙은 3.1.0(2025-12-08)까지 총 7회 릴리스된 실제 릴리스 주기를 가진다. <sup>[🔗](#source-3)</sup>
- 데이터 컨트랙트 버저닝은 추가적·하위 호환 변경을 우선하고, 파괴적 변경에는 신구 버전이 공존하는 전환 기간을 두는 것이 업계 관행이다. 컨트랙트는 "배포 파이프라인에서 검증돼야만 강제력이 있고, 문서로만 남으면 강제력이 없다." <sup>[🔗](#source-3)</sup>
- Snowplow의 Iglu 스키마 버전(major-minor-patch)은 같은 변경이라도 대상 데이터 창고에 따라 파괴적 여부가 달라질 수 있다 — 예를 들어 필드를 필수에서 선택으로 바꾸는 변경은 Snowflake·BigQuery에서는 비파괴적이지만 Redshift에서는 파괴적이다. <sup>[🔗](#source-3)</sup>
- 스키마 레지스트리(schema registry, 이벤트 스키마를 저장·조회하는 저장소)를 고를 때는 라이선스가 기능보다 먼저 갈림길이 된다. Iglu Server는 JSON Schema 전용 설계와 버저닝을 기본 제공해 기능은 가장 완결적이지만, 2024년 1월부터 적용된 Snowplow Limited Use License(SLULA)로 최신 버전의 상용(production) 사용에는 상업 라이선스가 필요하다. <sup>[🔗](#source-4)</sup>
- Confluent Schema Registry 공식 문서는 Avro를 "원래 기본 형식"으로 부르고, JSON Schema의 하위 호환성 규칙은 "다소 더 복잡해" 별도 심화 절에서 다룬다고 명시한다 — 형식 간 성숙도 차이가 남아 있다. <sup>[🔗](#source-4)</sup>
- Git 저장소를 레지스트리로 쓰는 자체 구현은 등록용 호출 창구(API)가 없어 코드 리뷰를 건너뛴 등록이 구조적으로 불가능하다는 장점이 있는 대신, 검증 규칙과 버전 호환성 검사를 직접 개발해야 한다. <sup>[🔗](#source-4)</sup>
- Riskified 사례는 ksqlDB가 하류 스키마를 자동 생성하고 자사 명명 규칙과 충돌하는 명명 방식을 강제해 스키마 통제권을 잃은 뒤, Flink로 옮겨 source·sink 양쪽에 데이터 계약을 명시적으로 정의하는 구조로 재구축했다 — "도구가 스키마를 자동 생성해 주는 편의"가 조직의 통제 규칙과 충돌할 수 있다는 사례다. <sup>[🔗](#source-4)</sup>
- Confluent Schema Registry는 Confluent Community License로 배포되며, 금지되는 것은 Confluent 제품과 경쟁하는 서비스형 제품을 제공하는 경우뿐이라 자체 호스팅 상용 운영은 무료다. 다만 보안 플러그인과 Schema Linking 같은 일부 기능에는 Enterprise 라이선스가 필요하다. <sup>[🔗](#source-5)</sup>
- 같은 공식 문서는 Kafka가 저장 백엔드이며 기본 이름 `_schemas`인 단일 파티션 Kafka 토픽을 고가용성 기록 로그로 쓴다고 명시한다 — 라이선스가 무료여도 Kafka 클러스터 운영이 전제된다. <sup>[🔗](#source-5)</sup>
- Confluent Cloud의 관리형 거버넌스 패키지는 Essentials(무료 구간에 스키마 100개, 최근 10분치 계보 조회, 서비스 수준 99.5%, 데이터 규칙 미포함)와 Advanced(스키마 20,000개, 최근 7일치 계보 조회, 서비스 수준 99.99%, 데이터 규칙 포함)로 나뉜다. <sup>[🔗](#source-5)</sup>
- Snowplow Limited Use License Agreement는 비운영·비상업 용도로만 사용을 허용하고 상용 운영 배포에는 상업 라이선스를 요구한다. 버전 1.0은 2024년 1월, 1.1은 2024년 12월에 적용됐고 라이선스 변경 이전의 핵심 구성 요소는 Apache 2.0으로 배포됐다. <sup>[🔗](#source-5)</sup>
- 자체 구현에서 비용이 몰리는 곳은 버전 호환성 검사다. JSON Schema용 공개 도구는 미성숙하다 — `getsentry/json-schema-diff`는 스스로를 진행 중인 도구라 소개하며 "명백히 파괴적인 변경을 찾는 최선의 노력 정도로 쓰고 그 이상은 기대하지 말라"고 적고 많은 JSON Schema 기능이 구현되지 않아 무시된다고 밝힌다. `IBM/jsonsubschema`는 스키마 진화 분석에 쓸 수 있다고 설명하면서도 아직 개발 초기 단계라고 밝힌다. <sup>[🔗](#source-5)</sup>
- Protobuf를 쓰면 기성 도구가 있다. `bufbuild/buf`(Apache 2.0)의 `buf breaking` 명령은 현재 스키마를 이전 버전과 비교해 소스·JSON·전송 형식의 비호환을 표시한다. <sup>[🔗](#source-5)</sup>

## 작동 방식

스키마를 먼저 강제하는 파이프라인(schema-first pipeline)은 전송 내용(payload)이 들어온 뒤 정상 경로와 실패 경로를 나눈다. 실패 경로는 데이터 유실을 줄이고 재처리 가능성을 남기지만, 운영 복잡도와 담당 소유권(ownership)을 요구한다. dbt 계약은 변환 단계(transform layer)에서 소비자가 보게 될 데이터 형태를 지키는 데 강하다. 행동데이터 화면 검증 제품은 이 하류 계약보다 앞에서 기대한 이벤트(expected event)가 생성됐는지를 봐야 한다.

데이터 컨트랙트 생태계는 표준 계층(무엇을 어떻게 적을지 정의하는 ODCS·ODPS·Iglu 스키마 형식)과 강제 계층(배포 파이프라인 검증, 대상 창고별 파괴 여부 판단)으로 나뉜다. 표준만 채택하고 강제 계층을 붙이지 않으면 컨트랙트는 문서로만 남는다.

레지스트리를 고를 때 드는 비용은 세 칸으로 나뉜다 — 라이선스, 운영, 그리고 직접 만들 때의 개발이다. 세 후보가 이 칸을 서로 다르게 채운다.

| 방식 | 라이선스 | 구축 | 운영 |
|---|---|---|---|
| 자체 구현(JSON Schema) | 무료 | 높음 — 버전 호환성 검사를 직접 만들어야 하고 공개 도구가 미성숙하다 | 낮음 — Git 저장소와 지속적 통합만 |
| 자체 구현(Protobuf) | 무료 | 낮음~중간 — `buf breaking`이 호환성 검사를 대신한다 | 낮음 |
| Confluent Schema Registry 자체 호스팅 | 무료(핵심 기능) | 낮음 | 중간~높음 — Kafka 클러스터 운영이 전제된다 |
| Snowplow Iglu Server | 상용 운영은 유료 | 낮음 | 중간 |

표가 뜻하는 것은 이렇다. 직접 만드는 방식은 라이선스와 운영 비용을 거의 0으로 낮추는 대신 개발 비용을 앞에서 낸다. 그리고 그 개발 비용의 크기는 **스키마 형식 결정**이 좌우한다 — 이벤트 스키마를 JSON Schema로 가면 가장 미성숙한 지점(호환성 검사)과 정면으로 겹치고, Protobuf로 가면 기성 도구가 그 자리를 메운다. <sup>[🔗](#source-5)</sup>

## 평가 기준

- 계약 대상(contract subject): 이벤트 전송 내용(event payload), 보강된 이벤트(enriched event), 테이블 행(table row), 모델 출력(model output) 중 무엇인가.
- 실패 격리(failure isolation): 잘못된 이벤트를 버리는가, 격리(quarantine)하는가, 재처리(replay)가 가능한가.
- 계보(lineage): 화면 행동부터 데이터 창고 행까지 추적할 수 있는가.
- 강제 비용(enforcement cost): 엄격한 차단(strict block)이 데이터 유실을 만들지 않는가.

## 모순

하류 검증이 강할수록 데이터 품질이 좋아지지만, 아예 빠진 이벤트(missing event)는 검증할 대상 자체가 없다. 이 차이를 문서에서 계속 분리해야 한다.

위 근거 중 "Confluent 공식 문서가 Avro를 원래 기본 형식으로 부르고 JSON Schema 하위 호환성 규칙을 다소 더 복잡하다고 명시한다"는 항목은 2026-07-27 재확인에서 그대로 확인되지 않았다. 재조회한 스키마 진화 문서와 개요 문서에는 그 표현이 없었고, 대신 "Protobuf와 JSON Schema도 각자의 호환성 규칙을 가지므로 Avro와 마찬가지로 하위·상위 호환을 유지하며 진화시킬 수 있다"는 취지의 서술이 있었다. 원 Source가 인용한 문서 판본이 바뀌었을 가능성이 있어 기존 claim을 삭제하지 않고 이 불일치를 기록해 둔다. 형식 간 성숙도 차이라는 결론 자체는 이 claim이 아니라 자체 구현 쪽 도구 성숙도(위 비용 표)로도 뒷받침된다.

## 미결 질문

- 화면 요소 지문(UI element fingerprint)과 이벤트 스키마 버전(event schema version)을 어떤 계약으로 묶을 것인가?
- 실패 이벤트 모델을 빠진 이벤트 증명(missing event proof)에도 적용할 수 있는가?
- `OQ-016` (부분 해소, 2026-07-27): 자체 구현(Git-as-registry) 방식의 실제 개발·유지보수 비용은 얼마나 되는가? 기성 레지스트리 대비 총소유비용은 어떠한가? → **비용 구조는 확정**됐다(위 표 참고). 자체 구현의 비용은 버전 호환성 검사에 몰리고 그 크기는 스키마 형식 결정이 좌우한다. **정확한 금액은 미해소** — 조직별 인건비, 스키마 변경 빈도, 기존 Kafka 보유 여부에 따라 달라진다.

## 제품 시사점

제품은 하류 계약을 대체하지 않고 상류 증거 계약(upstream evidence contract)을 추가해야 한다. 스키마 레지스트리(schema registry)와 연동하려면 이벤트 이름과 속성뿐 아니라 화면 경로(route), 화면 요소 지문(UI fingerprint), 빌드 버전(build version)도 기록해야 한다. 처음부터 새 컨트랙트 형식을 만들기보다 ODCS 같은 기존 표준의 확장 필드를 활용할 수 있는지 검토할 가치가 있고, "배포 파이프라인 검증이 있어야 강제력이 있다"는 점은 신규 제품이 지속적 통합(CI) 단계에 개입하는 검증 지점을 가져야 함을 시사한다.

## 관련 문서

- [[validation-layer-model|검증 계층 모델]] - contract 위치
- [[element-event-evidence|요소-이벤트 증거 모델]] - 상류 증거
- [[industry-event-governance-practices|실운영 조직의 이벤트 계측 거버넌스 사례]] - Iglu 스키마 레지스트리 운영 사례
- [[source-schema-registry-tco|자료 요약: 스키마 레지스트리 총소유비용]] - 라이선스·구축·운영 비용의 1차 근거
- [[key-terms|핵심 용어 해설]] - 반복되는 용어 풀이.

## 출처

- <a id="source-1"></a>[[source-schema-data-contracts|자료 요약: 스키마 및 데이터 계약 계층]] - `SRC-20260721-schema-data-contracts`
- <a id="source-2"></a>[[source-snowplow-dbt-data-quality-official|자료 요약: Snowplow와 dbt 공식 데이터 품질 문서]] - `SRC-20260721-snowplow-dbt-data-quality-official`
- <a id="source-3"></a>[[source-data-contract-ecosystem|자료 요약: 데이터 컨트랙트 거버넌스·버저닝 생태계]] - `SRC-20260723-data-contract-ecosystem`
- <a id="source-4"></a>[[source-schema-registry-candidate-comparison|자료 요약: 스키마 레지스트리 후보 비교]] - `SRC-20260724-schema-registry-candidate-comparison`
- <a id="source-5"></a>[[source-schema-registry-tco|자료 요약: 스키마 레지스트리 총소유비용]] - `SRC-20260727-schema-registry-tco`
