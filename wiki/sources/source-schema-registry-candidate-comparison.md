---
title: "자료 요약: 스키마 레지스트리 후보 비교"
type: source-summary
status: current
confidence: medium
created: 2026-07-24
updated: 2026-07-24
sources:
  - SRC-20260724-schema-registry-candidate-comparison
---

# 자료 요약: 스키마 레지스트리 후보 비교

## 현재 종합

스키마 레지스트리 선택은 라이선스가 기능보다 먼저 갈림길이 된다. Iglu Server는 기능은 가장 완결적이지만 2024년부터 상용 환경에는 상업 라이선스가 필요하고, Confluent Schema Registry는 Avro 중심으로 설계돼 JSON Schema 쪽 규칙이 상대적으로 덜 정리돼 있으며 Kafka 운영을 전제한다. Git 저장소를 레지스트리로 쓰는 자체 구현은 등록용 호출 창구(API)가 없어 코드 리뷰 없는 등록이 구조적으로 불가능하다는 장점이 있는 대신 검증 로직을 직접 만들어야 한다. <sup>[🔗](#source-1)</sup>

## 근거

- Iglu Server는 JSON Schema 전용 설계, REST API, SchemaVer 버저닝을 기본 제공하지만 2024년 1월부터 Snowplow Limited Use License(SLULA)가 적용돼 최신 버전의 상용 사용에는 상업 라이선스가 필요하다. <sup>[🔗](#source-1)</sup>
- Confluent Schema Registry 공식 문서는 Avro를 "원래 기본 형식"으로 부르고, JSON Schema의 하위 호환성 규칙은 "다소 더 복잡해" 별도 심화 절에서 다룬다고 명시한다. <sup>[🔗](#source-1)</sup>
- Wikimedia는 EventGate(HTTP→Kafka 프록시)가 이벤트를 Kafka에 싣기 전에 스키마와 대조 검증하며, 완전 호환으로 인정하는 유일한 변경은 선택적 필드 추가뿐이다. <sup>[🔗](#source-1)</sup>
- 당근마켓 이벤트센터는 이벤트 정의를 등록하면 CLI가 여러 플랫폼용 타입 안전 코드를 자동 생성해 컴파일 시점에 실수를 잡고, 준실시간 이벤트 조회로 수집 여부를 바로 확인할 수 있다. <sup>[🔗](#source-1)</sup>
- Riskified는 ksqlDB가 하류 스키마를 자동 생성하고 자사 명명 규칙과 충돌하는 명명 방식을 강제해 스키마 통제권을 잃자, Flink로 옮겨 source·sink 양쪽에 데이터 계약을 명시적으로 정의하는 구조로 재구축했다. <sup>[🔗](#source-1)</sup>

## 작동 방식

세 방식 모두 "누가 스키마를 통제하는가"라는 같은 질문에 다르게 답한다. Iglu·Confluent는 도구가 검증·호환성 검사를 대신해 주는 대신 라이선스·생태계 종속을 받아들여야 한다. 자체 구현은 통제권을 완전히 쥐는 대신 검증 로직을 스스로 책임진다. Riskified 사례는 이 통제권을 도구에 넘겼다가 되찾아온 실패 경로를 보여 준다.

## 한계

당근마켓 사례는 원문에 URL이 없어 별도로 검색해 확인했다. AWS Glue Schema Registry에 대한 원문의 언어 지원 제약 claim은 재확인 결과 2025년 11월 이후 사실과 달라 이번 자료에는 포함하지 않았다. Wikimedia의 "파괴적 변경 시 사전 조율 필요"라는 원문 서술도 1차 자료에서 명시적으로 확인되지 않아 제외했다.

## 모순

없음 — 기존 [[schema-and-data-contracts|스키마 및 데이터 계약]]·[[industry-event-governance-practices|실운영 조직의 이벤트 계측 거버넌스 사례]]의 결론과 상충하지 않고 범위를 넓힌다.

## 미결 질문

- `OQ-016`은 2026-07-27에 부분 해소했다 — 비용 구조는 확정됐고(자체 구현의 비용은 버전 호환성 검사에 몰리며 스키마 형식 결정이 크기를 좌우한다) 정확한 금액은 조직별이라 미해소로 남는다. 자세한 내용은 [[schema-and-data-contracts|스키마 및 데이터 계약]]과 [[open-questions|미결 질문]]을 확인한다.

## 제품 시사점

Riskified 사례는 이 프로젝트의 [[schema-and-data-contracts|스키마 및 데이터 계약]] 페이지가 이미 다루는 "하류 계약이 상류 누락을 못 본다"는 결론에 더해, "도구가 스키마를 자동 생성해 주는 편의가 조직의 명명·통제 규칙과 충돌할 수 있다"는 별도의 위험을 보여 준다.

## 관련 문서

- [[schema-and-data-contracts|스키마 및 데이터 계약]] - 레지스트리 비교 반영 대상
- [[industry-event-governance-practices|실운영 조직의 이벤트 계측 거버넌스 사례]] - 당근마켓·Riskified 사례 반영 대상
- [[key-terms|핵심 용어 해설]] - 반복되는 용어 풀이.

## 출처

- <a id="source-1"></a>[[source-schema-registry-candidate-comparison|자료 요약: 스키마 레지스트리 후보 비교]] - `SRC-20260724-schema-registry-candidate-comparison`
