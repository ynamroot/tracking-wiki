---
id: SRC-20260731-amplitude-acquisition-pricing
title: "Acquisition pricing for behavioral data collection tools: Amplitude/Iteratively and disclosed comparables"
status: needs-verification
source_type: documentation
original_url: ""
submitted_by: "내부 책상 조사 회차 — 1차 출처 접근 실패로 격리"
submitted_at: 2026-07-31
retrieved_at: 2026-07-31
issue_url: "https://github.com/ynamroot/tracking-wiki/issues"
language: en
publisher: "Twilio, Amplitude"
authors: []
published_at: ""
reliability: needs-verification
content_file: ""
content_sha256: ""
supersedes: []
---

# 행동데이터 수집 도구의 인수 가격

## Submitter Note

시장 규모 추정치보다 실제 거래 가격이 이 도구군의 가치를 더 직접 보여 준다는 판단에서 시작한 조사다. 조사 대상은 Amplitude가 트래킹 플랜 도구 Iteratively를 인수한 가격이었다.

**이 record가 `needs-verification`인 이유**: 핵심 수치의 1차 출처에 접근할 수 없었다. `sec.gov`는 여러 사용자 에이전트와 엔드포인트로 시도했으나 전부 HTTP 403("Your Request Originates from an Undeclared Automated Tool")을 반환했고, Amplitude 투자자 사이트(`investors.amplitude.com`)의 정적 파일도 HTTP 403이었다. 따라서 아래 Amplitude 관련 수치는 **원문 대조를 마치지 못한 상태**다.

## Research Questions

- Amplitude는 Iteratively 인수 가격을 공개했는가?
- 이 영역에서 가격이 공개된 거래는 무엇인가?

## Provenance

- **확인 완료(1건)**
  - https://www.twilio.com/en-us/press/releases/twilio-completes-acquisition-segment-market-leading-customer-data-platform — 2026-07-31 재조회, 인용 문장 대조 완료
- **접근 실패(전부 HTTP 403)**
  - https://www.sec.gov/Archives/edgar/data/1866692/000095017022001372/ampl-20211231.htm (Amplitude FY2021 Form 10-K)
  - https://www.sec.gov/Archives/edgar/data/1866692/000095017021003770 (Amplitude 2021년 3분기 Form 10-Q)
  - https://investors.amplitude.com/static-files/7624a924-4097-4315-8eb0-be01b5107d8f (같은 문서의 투자자 사이트 사본)
- 원문 보존 위치: 저작권상 원문을 복제하지 않고 URL, 조회 시도일, claim 단위 요약만 보존한다.

## Triage

- 판정: needs-verification
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-31
- 사유: 조사 범위에는 직접 해당하지만, 핵심 claim의 1차 출처 접근에 실패해 provenance를 재현할 수 없다. 확인된 Twilio 수치 1건만으로는 별도 Source로 승격할 근거가 얇다. 아래 미확인 claim이 확인되면 `accepted`로 승격한다.

## Extracted Content

### 확인된 것 — Twilio의 Segment 인수

Twilio 공식 보도자료(2020-11-02)는 다음과 같이 적는다. "This transaction is valued at approximately $3.2 billion in Twilio Class A common stock, on a fully diluted and cash free, debt free basis."

행동데이터 수집·고객데이터플랫폼 영역에서 가격이 명확히 공개된 거래다.

### 미확인 — Amplitude의 Iteratively 인수

Amplitude와 Iteratively는 **인수 발표 시 거래 조건을 공개하지 않았다**(2021-05-12 보도자료, "terms of the deal are not being disclosed"). 이 사실 자체는 여러 경로에서 일관되게 확인된다.

다만 검색 도구는 **Amplitude의 2021년 3분기 Form 10-Q에 2021년 인수 건의 총 대가가 950만 달러(현금 210만 달러 + 보통주 70만 주로 발행한 지분 740만 달러)로 기재돼 있다**고 보고했다. 검색 도구에 따르면 이 주석은 인수 대상을 이름 없이 "a privately-held company"로만 표기하며, Iteratively라는 특정은 (a) 시점이 2021년 5월로 맞고 (b) Amplitude에 그 해 다른 공개 인수가 없다는 정황에 근거한 **추론**이다.

**이 수치는 확인되지 않았다.** 두 층의 불확실성이 겹친다.

1. 950만 달러라는 수치 자체를 1차 문서에서 대조하지 못했다.
2. 설령 수치가 맞더라도, 그 주석이 Iteratively를 가리킨다는 것은 원문에 적힌 사실이 아니라 정황 추론이다.

제품 판단에 쓰려면 Amplitude의 2021년 3분기 Form 10-Q 주석을 직접 열어 (1) 금액과 (2) 대상 회사 표기 방식을 확인해야 한다.

### 미확인 — Amplitude의 Command AI 인수 (2024)

검색 도구는 이 건도 총 인수 가격이 공개되지 않았다고 보고했다. 같은 이유로 확인하지 못했다.

## Revision Notes

- 2026-07-31: `OQ-017` 후속 조사로 만들었다. Twilio 수치만 확인됐고 Amplitude 관련 수치는 1차 출처 접근 실패로 격리했다.
