---
id: SRC-20260727-human-approval-queue-bottleneck
title: "Human approval queues as a bottleneck: evidence from security alert triage, large-scale code review, and threshold-based auto-labeling"
status: accepted
source_type: report
original_url: ""
submitted_by: "내부 책상 조사(desk research) 회차 — URL·논문 ID를 재조회해 대조"
submitted_at: 2026-07-27
retrieved_at: 2026-07-27
issue_url: "https://github.com/ynamroot/tracking-wiki/issues"
language: en
publisher: "IDC/FireEye(Cybersecurity Dive 보도), Google(Software Engineering at Google), arXiv"
authors: []
published_at: ""
reliability: primary
content_file: ""
content_sha256: ""
supersedes: []
---

# 사람 승인 대기열의 병목: 인접 도메인 증거

## Submitter Note

`OQ-011`(자동 발견·초안 생성 도구에서 사람 승인 대기열이 새 병목이 되는 규모와 이를 다룬 사례)를 닫기 위한 내부 책상 조사 회차의 URL·논문 ID 목록이 입력이다. 조사 노트 자체는 비공개 제품 함의가 섞여 있어 저장하지 않는다.

**범위 경고**: 이 자료의 근거는 **전부 트래킹 도메인 밖**이다. 보안 알림 분류, 대규모 코드 리뷰, 기계학습 라벨링 세 도메인의 1차 자료이며, 트래킹 플랜 승인 대기열의 처리량 수치는 이번 조사에서 찾지 못했다. 따라서 이 자료를 근거로 삼는 결론은 "인접 도메인에서의 유추"임을 명시해야 한다.

**제외한 claim**: 조사 노트는 콘텐츠 모더레이션 사례("백로그 문제가 아니라 라우팅 문제")를 함께 제시했으나 노트 스스로 "수치는 예시성, 2차 자료"로 표시했고 1차 출처를 확인할 수 없어 제외했다.

## Research Questions

- 자동 생성물이 사람 승인을 거쳐야 할 때, 승인 대기열은 어느 규모에서 병목이 되는가?
- 이 병목을 실제로 다룬 사례와 완화 패턴은 무엇인가?

## Provenance

- 원문 확보 방법: 아래 자료를 2026-07-27에 각각 재조회해 인용 문장과 논문 식별자를 대조했다.
  - https://www.cybersecuritydive.com/news/security-alert-analyst-SOC-idc-fireeye/595111/ (IDC·FireEye 2021 설문 보도, 2021-02-16) — 확인 완료
  - https://abseil.io/resources/swe-book/html/ch22.html (Software Engineering at Google 22장, 대규모 변경) — 확인 완료
  - arXiv 2211.12620, "Promises and Pitfalls of Threshold-based Auto-labeling" (Harit Vishwakarma, Heguang Lin, Frederic Sala, Ramya Korlakai Vinayak, 2022-11-22 최초 공개, 2024-02-22 개정) — 확인 완료
- 원문 보존 위치: 저작권상 원문을 복제하지 않고 URL, 논문 식별자, 재조회일, claim 단위 요약만 보존한다.
- 원문과 record의 차이: 콘텐츠 모더레이션 claim을 제외했다(위 Submitter Note 참고). IDC·FireEye 설문은 조사 기관의 원 보고서가 아니라 이를 보도한 기사를 통해 확인했으므로 그 경로를 명시한다.

## Triage

- 판정: accepted
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-27
- 사유: 세 자료 모두 provenance를 재현할 수 있고 `OQ-011` 조사 범위에 관련된다. 다만 근거가 트래킹 도메인 밖이라는 한계를 record와 반영 문서에 명시하는 조건으로 채택한다.

## Extracted Content

### 대기열이 차면 사람은 무시하기 시작한다 — 보안 알림 분류

IDC가 FireEye와 함께 수행해 2021년 2월 16일 보도된 설문은 미국 보안관제센터(SOC) 종사자 300명과 관리형 보안 서비스 제공자(MSSP) 50곳을 대상으로 했다. 핵심 결과는 "More than one-third of IT security managers and security analysts ignore threat alerts when the queue is full."이다. 오탐률은 관리형 서비스 제공자 쪽이 더 높아 "MSSPs are experiencing higher rates of false positive alerts, receiving them 53% of the time, compared to 45% in SOCs."로 보도됐다. 또한 "One-quarter of analysts worry 'a lot' about missing alerts"였다.

### 규모가 커지면 승인 자체를 자동화한다 — Google의 대규모 변경

Google의 엔지니어링 관행을 정리한 22장은 자동 변경 생성 도구 Rosie를 다룬다. 처리량에 대해 "we are able to effectively create, test, review, and submit thousands of changes per day across all of Google's codebase"라고 적는다. 이 규모에서 사람이 하나씩 보는 방식은 성립하지 않으므로 검토 자체를 갈라 놓는다 — "Instead of reviewing each change individually, global reviewers use a separate set of pattern-based tooling to review each of the changes and automatically approve ones that meet their expectations." 사람은 예외만 본다 — "they need to manually examine only a small subset that are anomalous because of merge conflicts or tooling malfunctions, which allows the process to scale very well."

### 임계 기반 자동 승인은 연구된 완화책이다 — 기계학습 라벨링

arXiv 2211.12620 "Promises and Pitfalls of Threshold-based Auto-labeling"은 사람이 만든 검증 데이터로 신뢰도 임계값을 정하고 그 위는 기계가 라벨을 붙이는 방식을 다룬다 — "Threshold-based auto-labeling (TBAL), where validation data obtained from humans is used to find a confidence threshold above which the data is machine-labeled, reduces reliance on manual annotation." 논문은 이 방식이 약한 모델로도 상당량을 라벨링할 수 있음을 보이면서, 동시에 이런 체계가 예상보다 많은 검증 데이터를 요구할 수 있다는 한계를 함께 제시한다.

## Revision Notes

- 2026-07-27: 내부 책상 조사 회차의 URL·논문 ID를 재조회해 Source record를 만들었다. 1차 출처를 확인할 수 없는 콘텐츠 모더레이션 claim은 제외했고, 근거가 전부 트래킹 도메인 밖이라는 범위 한계를 명시했다.
