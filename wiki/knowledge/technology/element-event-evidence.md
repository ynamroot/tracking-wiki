---
title: 요소-이벤트 증거 모델
type: concept
status: current
confidence: medium
created: 2026-07-22
updated: 2026-07-31
sources:
  - SRC-20260721-avo
  - SRC-20260721-amplitude-data-ampli
  - SRC-20260721-autocapture-tag-managers
  - SRC-20260721-tracking-governance-remaining-tools
  - SRC-20260721-snowplow-dbt-data-quality-official
  - SRC-20260722-commercial-tools-survey
  - SRC-20260722-commercial-tools-official-docs
---

# 요소-이벤트 증거 모델

## 현재 종합

요소-이벤트 증거 모델은 이 프로젝트의 핵심 차별화 후보이다. 목표는 화면 요소, 사용자 행동, 실제 발생한 이벤트, 전송 내용의 규칙, 도착한 분석 도구, 배포 버전 정보를 하나의 증거 묶음으로 연결하는 것이다. 기존 도구는 이 사슬의 일부만 본다. 상용 도구 조사와 공식 문서 보강은 선택자(selector), 이름표(label), 태그 트리거(tag trigger), 사용자 여정(journey) 같은 부분 기술이 이미 있지만, 이들을 행동데이터 검증용 증거 묶음으로 합치는 계층은 약하다는 점을 보강한다. <sup>[🔗](#source-1)</sup> <sup>[🔗](#source-2)</sup> <sup>[🔗](#source-3)</sup> <sup>[🔗](#source-4)</sup> <sup>[🔗](#source-6)</sup> <sup>[🔗](#source-7)</sup>

## 근거

- Avo Journeys는 설계 단계의 화면 이미지와 행동 매핑을 제공하지만, 실제 실행 중 이벤트가 발생했다는 증거와는 다르다. <sup>[🔗](#source-1)</sup>
- Amplitude Visual Labeling은 자동 수집된 원시 클릭과 화면 구조를 바탕으로 이름표를 붙이는 별도 흐름이다. <sup>[🔗](#source-2)</sup>
- 오토캡처 도구는 원시 행동을 수집하지만, 그 행동이 어떤 사업적 의미를 갖는지 정하고 검증하는 일은 남는다. <sup>[🔗](#source-3)</sup>
- 인접 도구 Source는 요소↔이벤트 시각 매핑·증빙이 거의 모두 약하다고 정리한다. <sup>[🔗](#source-4)</sup>
- Snowplow와 dbt 관련 Source는 실패 기록(failure artifact)과 계약 강제(contract enforcement)의 안전 모델(safety model)을 참고하게 해준다. <sup>[🔗](#source-5)</sup>
- Heap, PostHog, Amplitude, GTM 공식 문서는 이름표(label), 액션(action), 트리거(trigger)가 선택자나 DOM 조건에 기대는 경우가 있음을 보여준다. 선택자는 빠르게 시작하기 쉽지만 화면 구조가 바뀌면 같은 요소를 안정적으로 찾기 어렵다. <sup>[🔗](#source-7)</sup>

## 작동 방식

증거 묶음은 최소한 다음 정보를 가져야 한다: 화면 경로와 배포 버전, 요소 지문, 화면 요소를 찾는 단서, 화면 캡처, 행동 종류, 기대 이벤트, 실제 네트워크 요청이나 SDK가 보낸 내용, 스키마 검증 결과, 목적지 도착 여부, 시간, 재실행 명령. 요소 지문은 선택자(selector) 하나만 쓰면 쉽게 깨진다. 역할, 텍스트, 위치, 화면 구조, 시각적 단서를 함께 조합해야 한다.

상용 도구들은 보통 증거의 한 조각만 남긴다. 태그 감사 도구는 네트워크 요청과 규칙 위반을 잘 남기고, 오토캡처 도구는 원시 클릭과 사후에 붙인 이름표(label)를 남기며, 태그매니저는 트리거(trigger)와 태그 발화(tag firing)를 보여준다. 이 프로젝트의 증거 모델은 이 조각들을 한 화면 행동 단위로 묶는 것을 목표로 해야 한다.

## 평가 기준

- 안정성: 화면 구조, 문구, CSS 클래스(class), 배치(layout)가 바뀌어도 같은 요소를 찾는가.
- 구별력: 비슷한 버튼을 서로 혼동하지 않는가.
- 설명 가능성: 실패했을 때 어떤 요소와 어떤 기대 이벤트가 맞지 않았는지 사람이 이해할 수 있는가.
- 안전성: 자동 수정 전에 사람이 승인할 만큼 증거가 충분한가.

## 모순

요소 지문이 정확하다는 실증 Source는 아직 없다. 이 페이지는 제품 가설이지 검증된 사실이 아니다.

## 미결 질문

- `OQ-005`: 실제 제품 개편에서 달성해야 할 정확도와 안전 기준은 무엇인가? (2026-07-31 baseline 범위 밖으로 이관 — 시제품 실험으로만 닫히므로 별도 milestone에서 다룬다. 해소된 것이 아니다)
- `OQ-008`: 대표 UI 변경 dataset을 어떻게 구성할 것인가? (2026-07-31 baseline 범위 밖으로 이관)
- `OQ-010` (해소, 2026-07-27): 화면 증거(스크린샷)의 개인정보 마스킹과 보존 기한 관행·규제 요구는 무엇인가? → **입력창 기본 마스킹과 사용자 기기 억제가 업계 기본값**이고, 보존 기한은 요금제가 아니라 목적이 정한다. 자세한 내용은 [[screen-evidence-privacy|화면 증거의 개인정보 보호]]를 확인한다.

## 제품 시사점

초기 제품은 자동 수정보다 증거를 먼저 보여주는(proof-first) 방식으로 시작해야 한다. 사람에게 “이 요소가 이 이벤트를 내야 하는데 이번 빌드(build)에서 안 나왔다”를 재현 가능하게 보여주는 것이 우선이다.

## 관련 문서

- [[autonomous-traversal-evaluation|자율 순회 평가 기준]] - 증거 수집 자동화
- [[screen-evidence-privacy|화면 증거의 개인정보 보호]] - 화면 캡처를 증거로 쓸 때의 마스킹·보존 요건
- [[schema-and-data-contracts|스키마 및 데이터 계약]] - 하류 계약 연결
- [[key-terms|핵심 용어 해설]] - 요소 지문과 증거 용어 풀이

## 출처

- <a id="source-1"></a>[[source-avo|자료 요약: Avo]] - `SRC-20260721-avo`
- <a id="source-2"></a>[[source-amplitude-data-ampli|자료 요약: Amplitude Data 및 Ampli SDK]] - `SRC-20260721-amplitude-data-ampli`
- <a id="source-3"></a>[[source-autocapture-tag-managers|자료 요약: 오토캡처와 태그매니저]] - `SRC-20260721-autocapture-tag-managers`
- <a id="source-4"></a>[[source-tracking-governance-remaining-tools|자료 요약: 트래킹 거버넌스 및 인접 도구]] - `SRC-20260721-tracking-governance-remaining-tools`
- <a id="source-5"></a>[[source-snowplow-dbt-data-quality-official|자료 요약: Snowplow와 dbt 공식 데이터 품질 문서]] - `SRC-20260721-snowplow-dbt-data-quality-official`
- <a id="source-6"></a>[[source-commercial-tools-survey|자료 요약: 상용 도구 조사]] - `SRC-20260722-commercial-tools-survey`
- <a id="source-7"></a>[[source-commercial-tools-official-docs|자료 요약: 상용 도구 공식 문서 보강]] - `SRC-20260722-commercial-tools-official-docs`
