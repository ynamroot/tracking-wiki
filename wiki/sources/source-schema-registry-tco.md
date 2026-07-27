---
title: "자료 요약: 스키마 레지스트리 총소유비용"
type: source-summary
status: current
confidence: medium
created: 2026-07-27
updated: 2026-07-27
sources:
  - SRC-20260727-schema-registry-tco
---

# 자료 요약: 스키마 레지스트리 총소유비용

## 현재 종합

비용의 구조는 세 칸으로 나뉜다. 라이선스, 운영, 그리고 직접 만들 때의 개발이다. Confluent Schema Registry는 자체 호스팅 상용 운영이 라이선스상 무료지만 Kafka 운영 비용을 전제하고, Snowplow Iglu는 상용 운영에 별도 상업 라이선스가 필요하다. 직접 만드는 방식은 라이선스와 운영 비용이 거의 0에 수렴하는 대신 개발 비용을 앞에서 낸다. <sup>[🔗](#source-1)</sup>

그 개발 비용이 어디에 몰리는지가 이 자료의 핵심이다. **버전 호환성 검사**이고, 스키마 형식이 JSON Schema인지 Protobuf인지에 따라 크기가 크게 달라진다. <sup>[🔗](#source-1)</sup>

## 근거

- Confluent Schema Registry 공식 문서는 이 제품이 Confluent Community License로 배포된다고 적고, 보안 플러그인과 Schema Linking 같은 일부 기능에는 Enterprise 라이선스가 필요하다고 밝힌다. <sup>[🔗](#source-1)</sup>
- Confluent Community License 자주 묻는 문서는 금지되는 것이 "Confluent 제품과 경쟁하는 서비스형 소프트웨어·플랫폼·인프라 제공"뿐이며, 그에 해당하지 않으면 라이선스 변경의 영향을 받지 않는다고 정리한다 — 자체 호스팅 상용 운영은 무료다. <sup>[🔗](#source-1)</sup>
- Confluent 공식 문서는 Kafka가 저장 백엔드이며 기본 이름 `_schemas`인 단일 파티션 Kafka 토픽을 고가용성 기록 로그로 쓴다고 명시한다 — 라이선스가 무료여도 Kafka 클러스터 운영이 전제된다. <sup>[🔗](#source-1)</sup>
- Confluent Cloud의 관리형 거버넌스 패키지는 Essentials와 Advanced 둘이다. Essentials는 무료 구간에 스키마 100개, 최근 10분치 계보 조회, 서비스 수준 99.5%를 포함하고 데이터 규칙은 포함하지 않는다. Advanced는 스키마 20,000개, 최근 7일치 계보 조회, 서비스 수준 99.99%, 데이터 규칙, 비즈니스 메타데이터를 포함한다. <sup>[🔗](#source-1)</sup>
- Snowplow Limited Use License Agreement는 비운영·비상업 용도로만 사용을 허용하며, 상용 운영 배포는 상업 라이선스를 요구한다. 버전 1.0은 2024년 1월, 1.1은 2024년 12월에 적용됐고, 라이선스 변경 이전의 핵심 구성 요소는 Apache 2.0으로 배포됐다. <sup>[🔗](#source-1)</sup>
- JSON Schema용 호환성 검사 도구는 미성숙하다. `getsentry/json-schema-diff`는 스스로를 진행 중인 도구라 소개하며 "지속적 통합에서 명백히 파괴적인 변경을 찾는 최선의 노력 정도로 쓰고 그 이상은 기대하지 말라"고 적고, 많은 JSON Schema 기능이 구현되지 않아 무시된다고 밝힌다. <sup>[🔗](#source-1)</sup>
- `IBM/jsonsubschema`는 한 스키마가 다른 스키마의 부분집합인지 판정해 스키마 진화 분석과 하위 호환 확인에 쓸 수 있다고 설명하지만, 아직 개발 초기 단계라고 밝힌다. <sup>[🔗](#source-1)</sup>
- Protobuf를 쓰면 기성 도구가 있다. `bufbuild/buf`(Apache 2.0)의 `buf breaking` 명령은 현재 스키마를 이전 버전과 비교해 소스·JSON·전송 형식의 비호환을 표시한다. <sup>[🔗](#source-1)</sup>

## 작동 방식

직접 만드는 방식에서 필요한 일은 크게 셋이다. 스키마 자체가 규칙에 맞는지 검증하기, 새 버전이 이전 버전과 호환되는지 판정하기, 배포 파이프라인에 이 검사를 붙이기다. 첫 번째와 세 번째는 성숙한 도구가 많아 비용이 낮다. 두 번째가 비용이 몰리는 지점이고, 여기서 스키마 형식이 갈림길이 된다.

## 한계

정확한 달러 금액은 이 자료로 낼 수 없다. 조직마다 인건비, 스키마 변경 빈도, Kafka 보유 여부가 다르기 때문이다. Confluent Cloud의 실제 가격 수치는 공식 패키지 문서가 별도 가격 페이지로 넘겨 이번 조사에서 확정하지 않았다.

완전 오픈소스 대안 레지스트리는 1차 자료를 확인하지 않아 다루지 않았다.

## 모순

없음 — 기존 [[schema-and-data-contracts|스키마 및 데이터 계약]]이 기록한 레지스트리 3종 비교와 상충하지 않고 비용 축을 보탠다.

## 미결 질문

- `OQ-016`은 이 자료로 부분 해소했다. 정확한 달러 총소유비용은 조직별이라 미해소로 남는다. 자세한 내용은 [[schema-and-data-contracts|스키마 및 데이터 계약]]과 [[open-questions|미결 질문]]을 확인한다.

## 제품 시사점

직접 구현을 검토한다면 시범 구현에서 실측할 대상이 명확해진다 — 버전 호환성 검사를 만드는 공수다. 그리고 그 공수는 스키마 형식 결정에 크게 좌우되므로, 형식 결정을 비용 판단보다 먼저 두면 안 된다.

## 관련 문서

- [[schema-and-data-contracts|스키마 및 데이터 계약]] - 이 자료를 반영한 지식 페이지
- [[source-schema-registry-candidate-comparison|자료 요약: 스키마 레지스트리 후보 비교]] - 같은 3종의 기능·라이선스 비교
- [[key-terms|핵심 용어 해설]] - 반복되는 용어 풀이.

## 출처

- <a id="source-1"></a>[[source-schema-registry-tco|자료 요약: 스키마 레지스트리 총소유비용]] - `SRC-20260727-schema-registry-tco`
