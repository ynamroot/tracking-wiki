---
id: SRC-20260727-synthetic-traffic-isolation-practices
title: "Synthetic and bot traffic isolation practices across analytics vendors"
status: accepted
source_type: documentation
original_url: ""
submitted_by: "내부 책상 조사(desk research) 회차 — URL 목록을 재조회해 대조"
submitted_at: 2026-07-27
retrieved_at: 2026-07-27
issue_url: "https://github.com/ynamroot/tracking-wiki/issues"
language: en
publisher: "Google, Mixpanel, Amplitude, Twilio Segment, Snowplow, ObservePoint"
authors: []
published_at: ""
reliability: primary
content_file: ""
content_sha256: ""
supersedes: []
---

# 합성·봇 트래픽 격리 관행

## Submitter Note

`OQ-009`(운영 환경 자동 순회가 만드는 합성 이벤트의 식별·격리 관행)를 닫기 위한 내부 책상 조사 회차에서 나온 URL 목록이 입력이다. 조사 노트 자체는 시장 사실과 비공개 제품 함의가 섞여 있어 이 저장소에 보존하지 않는다 — `AGENTS.md` 공통 규칙(비공개 제품 초안의 문장·내부 용어를 옮기지 않는다)에 따른 의도적 배제이며, `content_file`이 비어 있는 이유다. 이 record는 노트의 해석이 아니라 각 URL의 원문을 2026-07-27에 직접 재조회해 확인한 문장만 담는다.

**제외한 claim**: 조사 노트는 MRC(Media Rating Council)와 IAB의 무효 트래픽(IVT) 가이드라인에서 GIVT(일반 무효 트래픽)와 SIVT(정교한 무효 트래픽)의 구분을 인용했으나, 해당 원문이 로그인 뒤에 있어 이 저장소의 상시 규칙(유료·비공개 원문 인용 금지)상 인용할 수 없다. 따라서 GIVT/SIVT 용어와 "인증 측정기관 필수" 서술은 전부 제외했다. IAB International Spiders and Bots List는 Google과 Snowplow 공식 문서가 스스로 인용하고 있어 그 범위에서만 남겼다.

## Research Questions

- 운영 환경에서 자동 순회(합성 트래픽)가 만드는 이벤트를 실사용 분석 데이터에서 식별하고 분리하는 업계 관행은 무엇인가?
- 격리는 삭제로 하는가, 표시(태깅)로 하는가?

## Provenance

- 원문 확보 방법: 아래 URL을 2026-07-27에 각각 재조회해 인용 문장을 원문과 대조했다.
  - https://support.google.com/analytics/answer/9888366 (GA4 알려진 봇·스파이더 제외) — 확인 완료
  - https://docs.mixpanel.com/docs/debugging/bot-traffic (Mixpanel 봇 트래픽) — 확인 완료
  - https://amplitude.com/docs/faq/block-and-filter-internal-users (Amplitude 내부 사용자 차단·필터) — 확인 완료
  - https://segment.com/docs/segment-app/set-up-envs/ (Segment 운영·테스트 환경 분리) — 확인 완료(직접 조회가 403으로 막혀 검색 색인의 동일 문서 본문으로 대조)
  - https://docs.snowplow.io/docs/pipeline/enrichments/available-enrichments/iab-enrichment/ (Snowplow IAB Spiders and Robots enrichment) — 확인 완료
  - https://help.observepoint.com/en/articles/9101465 (ObservePoint 고정 IP·user agent) — 확인 완료
- 원문 보존 위치: 저작권상 원문을 복제하지 않고 URL, 재조회일, claim 단위 요약만 보존한다.
- 원문과 record의 차이: 조사 노트의 MRC/IAB IVT 관련 서술은 원문이 로그인 뒤라 전부 제외했다. 노트의 "우리 도구 함의" 절은 비공개 제품 설계라 옮기지 않았다.

## Triage

- 판정: accepted
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-27
- 사유: 전부 벤더 공식 문서라 provenance를 재현할 수 있고, `OQ-009`의 조사 범위에 직접 해당하며 기존 accepted Source와 중복이 아니다. 인용 불가 원문(MRC/IAB IVT 가이드라인)에 의존하는 claim은 제외했으므로 `needs-verification` 격리는 필요하지 않다.

## Extracted Content

### 삭제형 — 아예 들이지 않는다

- **Google Analytics 4**: "In Google Analytics properties, traffic from known bots and spiders is automatically excluded." 이 제외는 끌 수 없고 얼마나 걸러졌는지도 볼 수 없다 — "At this time, you cannot disable known bot traffic exclusion or see how much known bot traffic was excluded." 판정 근거는 "a combination of Google research and the International Spiders and Bots List, maintained by the Interactive Advertising Bureau"다.
- **Mixpanel**: "Anytime our ingestion API detects the `$ignore` property on an event, it drops that event from ingestion." 자바스크립트 수집 도구가 기본으로 거르는 봇은 Yahoo! Slurp, bingbot/2.0, Googlebot/2.1, Baiduspider/2.0, YandexBot/3.0 다섯 종이다. 그 밖의 합성 트래픽에 대해서는 직접 표시하도록 권한다 — "Attach `$ignore: true` as an event property whenever the request originates from an internal IP range or an internal service account."

### 태깅형 — 남기되 표시한다

- **Snowplow**: "The IAB Spiders and Robots enrichment uses the IAB/ABC International Spiders and Bots List to determine whether an event was produced by a user or a robot/spider based on its IP address and user agent." 판정 결과는 이벤트를 지우는 대신 붙인다 — "This enrichment adds a `spiders_and_robots` entity to the enriched event." 이 엔티티는 `spiderOrRobot`(참·거짓), `category`, `reason`, `primaryImpact` 네 필드를 가진다.

### 환경 분리 — 애초에 섞이지 않게 한다

- **Amplitude**: "Amplitude recommends setting up a development project alongside your production project, and sending test data to the development project only." 그래도 운영 환경 테스트가 내부 데이터를 흘려보낼 수 있음을 인정하고("Testing your production environment can still send internal data into your production project."), 조직 IP 기반 차단 필터를 함께 쓰도록 안내한다 — "You can block all internal event data originating from your organization's IP address from ingestion into Amplitude Analytics."
- **Twilio Segment**: 환경(운영·개발·스테이징)마다 별도 소스를 만들고 소스마다 다른 쓰기 키(write key)를 쓰도록 권한다. 이유는 테스트·개발 활동이 운영 시스템을 잘못된 데이터로 채우는 것을 막기 위해서다.

### 합성 트래픽을 만드는 쪽의 책임 경계

- **ObservePoint**: 스캔에 쓰는 IP는 고정이고("These IP addresses are static and will not change without notice.") 대부분의 식별자에 "ObservePoint" 이름이 들어간다. 다만 분석 도구에서 빼는 일은 고객 몫으로 남긴다 — "If your analytics system counts ObservePoint traffic, your analytics metrics will be inflated because each ObservePoint Audit and journey will be counted as a visitor to your site." 문서는 Adobe Analytics와 GA4에서 제외하는 방법을 안내하는 형태다.

## Revision Notes

- 2026-07-27: 내부 책상 조사 회차의 URL 목록을 재조회해 Source record를 만들었다. 로그인 뒤 원문(MRC/IAB IVT 가이드라인)에 의존하는 claim은 인용 금지 규칙에 따라 전부 제외했다.
