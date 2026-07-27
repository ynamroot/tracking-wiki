---
id: SRC-20260727-behavioral-internal-data-fusion
title: "Joining behavioural event data with internal service data under privacy law: pseudonymisation, warehouse-side identity resolution, and Korean PIPA combination rules"
status: accepted
source_type: documentation
original_url: ""
submitted_by: "내부 책상 조사(desk research) 회차 — URL·법령 조문을 재조회해 대조"
submitted_at: 2026-07-27
retrieved_at: 2026-07-27
issue_url: "https://github.com/ynamroot/tracking-wiki/issues"
language: en
publisher: "Snowplow, RudderStack, 대한민국 국가법령정보"
authors: []
published_at: ""
reliability: primary
content_file: ""
content_sha256: ""
supersedes: []
---

# 행동데이터와 내부 서비스 데이터의 결합

## Submitter Note

`OQ-014`(외부망 행동 분석 도구와 내부망 서비스 데이터의 결합을 개인정보·보안 요구를 지키며 구현하는 방법)를 닫기 위한 내부 책상 조사 회차의 URL·법령 조문 목록이 입력이다. 조사 노트 자체는 비공개 제품 함의가 섞여 있어 저장하지 않는다.

**제외한 claim 3건**:
1. 조사 노트는 서버사이드 태깅으로 개인정보를 제거한 뒤 서버 간 전송하는 패턴을 제시하면서 스스로 "벤더 블로그 근거, Google 공식 확인 필요"라고 표시했다. 재조회로 공식 확인을 얻지 못해 제외했다.
2. 유럽 개인정보보호이사회(EDPB)의 2022년 구속 결정 3/2022(Meta 사안)를 행동광고 적법근거 판단 근거로 인용했으나, 원문 조회가 실패했고 조사 노트 스스로 "Meta 사안 한정이며 '동의 필수'로 일반화하는 것은 벤더의 과잉일반화"라고 경고했다. 제외했다.
3. 데이터 클린룸과 Reverse ETL 패턴은 1차 자료를 확보하지 못해 제외했다.

## Research Questions

- 행동 이벤트를 외부 도구로 보내면서 원본 개인정보는 내보내지 않고 나중에 조인할 수 있게 하는 기술은 무엇인가?
- 신원 해석을 어디에서 수행하는가?
- 한국 개인정보보호법은 결합을 어떤 기준으로 나누는가?

## Provenance

- 원문 확보 방법: 아래 자료를 2026-07-27에 각각 재조회해 인용 문장과 조문을 대조했다.
  - https://docs.snowplow.io/docs/pipeline/enrichments/available-enrichments/pii-pseudonymization-enrichment/ (Snowplow 개인정보 가명화) — 확인 완료
  - https://docs.snowplow.io/docs/get-started/ (Snowplow 배포 형태) — 확인 완료
  - https://www.rudderstack.com/product/profiles/ (RudderStack Profiles) — 확인 완료
  - 개인정보보호법 제28조의2, 제28조의3 (국가법령정보 미러, 2026-03-10 기준) — 확인 완료
- 원문 보존 위치: 저작권상 원문을 복제하지 않고 URL, 재조회일, claim 단위 요약만 보존한다. 법령 조문은 조문 번호와 인용문으로 보존한다.
- 원문과 record의 차이: 서버사이드 태깅, 유럽 개인정보보호이사회 결정, 데이터 클린룸·Reverse ETL 관련 claim을 제외했다(위 Submitter Note 참고).

## Triage

- 판정: accepted
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-27
- 사유: 벤더 공식 문서와 법령 원문이라 provenance를 재현할 수 있고 `OQ-014` 조사 범위에 직접 해당한다. 확인되지 않은 claim은 제외했으므로 `needs-verification` 격리가 필요하지 않다.

## Extracted Content

### 결정적 가명화 — 원본을 내보내지 않고도 나중에 붙일 수 있게 한다

Snowplow의 개인정보 가명화 기능은 MD5, SHA-1, SHA-256, SHA-384, SHA-512, MD2 해시를 지원한다. 핵심은 소금값(salt)을 고정하는 것이다 — "Once you've started using the enrichment, it's important to keep the same `salt` value in order to maintain the same hashed output for the same input. This is crucial for use cases where you need to join events on hashed PII fields." 익명 모드에만 적용하는 선택지도 있다 — "When `anonymousOnly` is set to `true`, PII fields are masked only in events tracked in anonymous mode, i.e. when the `SP-Anonymous` header is present."

### 배포 위치 — 파이프라인을 고객 클라우드 안에 둘 수 있다

Snowplow 공식 문서는 두 가지 형태를 제시한다. "Private Managed Cloud is a version of Snowplow hosted in your own cloud account, using your data warehouse or lake."이고, 자체 호스팅(Self-Hosted)은 "you deploy and host everything."이다.

### 신원 해석 위치 — 고객 데이터 창고 안에서 수행한다

RudderStack Profiles는 "Profiles generates auditable, portable code that runs in your own data cloud"라고 설명한다. 설정 방식도 명시돼 있다 — "Instead of writing complex code, you define your input tables and unique identifiers in straightforward config files. Then Profiles uses its powerful semantic models to build a robust identity graph in your data cloud."

### 한국 개인정보보호법 — 결합 주체가 갈림길이다

- **제28조의2(가명정보의 처리 등) 제1항**: "개인정보처리자는 통계작성, 과학적 연구, 공익적 기록보존 등을 위하여 정보주체의 동의 없이 가명정보를 처리할 수 있다." 제2항은 제3자 제공 시 "특정 개인을 알아보기 위하여 사용될 수 있는 정보를 포함해서는 아니 된다"고 정한다.
- **제28조의3(가명정보의 결합 제한) 제1항**: "제28조의2에도 불구하고 통계작성, 과학적 연구, 공익적 기록보존 등을 위한 **서로 다른 개인정보처리자 간**의 가명정보의 결합은 보호위원회 또는 관계 중앙행정기관의 장이 지정하는 전문기관이 수행한다." 제2항은 반출 시 "가명정보 또는 제58조의2에 해당하는 정보로 처리한 뒤 전문기관의 장의 승인을 받아야 한다"고 정한다. 제3항은 세부 절차를 대통령령에 위임한다.

## Revision Notes

- 2026-07-27: 내부 책상 조사 회차의 URL·법령 조문을 재조회해 Source record를 만들었다. 공식 확인을 얻지 못한 claim 3건을 제외했다.
