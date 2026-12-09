---
id: SRC-20260731-affiliate-instrumentation-interview
title: "익명 계열사 인터뷰 메모 — 데이터 수집 설계와 변경 대응 공수"
status: accepted
source_type: interview
original_url: ""
submitted_by: "PO"
submitted_at: 2026-07-31
retrieved_at: 2026-07-31
issue_url: ""
language: ko
publisher: "tracking-wiki internal research"
authors: []
published_at: "2026-07-31"
reliability: secondary
content_file: ""
content_sha256: ""
supersedes: []
---

# 익명 계열사 인터뷰 메모 — 데이터 수집 설계와 변경 대응 공수

## Submitter Note

PO가 설문을 발송하지 않은 다른 계열사와의 인터뷰 메모 요약을 제출했다. 공개 저장소에는 회사명, 참석자, 비공개 제품 초안과 연결될 수 있는 내부 용어를 기록하지 않는다.

## Research Questions

- `OQ-002` 첫 최소기능제품이 해결할 가장 급한 성과는 무엇인가?
- `OQ-003` 행동데이터 수집 자동화의 가치 제안을 어떤 행동 증거로 검증할 것인가?
- `OQ-004` 현재 계측 구현·검수·재작업에 드는 시간과 비용은 얼마인가?

## Provenance

- 원문 확보 방법: PO가 인터뷰 메모의 요약을 대화로 제출했다.
- 원문 보존 위치: 저장소 밖. 녹취나 전체 메모는 제공되지 않았다.
- 동의·익명화: 회사와 참석자를 식별할 내용은 제출되지 않았다. 인터뷰 동의 범위는 별도 문서로 확인되지 않았다.
- 한계: 원문 대조가 불가능하고 정량 시간·비용이 없어 인터뷰 참여자의 문제 인식과 제안만 보존한다.

## Triage

- 판정: `accepted` (`reliability: secondary`)
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-31
- 사유: 조사 범위와 직접 관련되고 exact duplicate가 아니다. 다만 원문 인터뷰가 아닌 제출자 요약이며 정량 근거와 동의 기록이 없어 `secondary`로 분류한다.

## Extracted Content

- 기획자와 개발자에게 가장 큰 어려움은 데이터 수집을 위한 설계, 코드 삽입, 관리, 추적 과정의 높은 공수라는 의견이 나왔다.
- 서비스 개편이나 앱 업데이트가 기존 계측 코드를 깨뜨릴 수 있어 변경 이후 대응 부담이 생긴다는 의견이 나왔다.
- 데이터 수집과 설계의 자동화가 기획·개발 사이의 소통 비용과 구현 자원을 줄일 수 있다는 제안이 나왔다.
- 서비스 구조가 바뀌어도 수집을 유지하려면 표준화된 소프트웨어 개발 도구 모음(SDK)과 변경 이후 자동 점검 기능이 필요하다는 제안이 나왔다.

## Interpretation Boundary

이 Source는 “공수가 높다”는 문제 인식과 자동화 방향을 제공하지만 현재 공수, 장애 빈도, 절감 가능 시간은 수치화하지 않는다. 제품 임팩트의 크기를 산정하려면 실제 작업 시간, 변경 횟수, 파손 발견 시간, 재작업량을 후속 인터뷰나 업무 기록으로 확인해야 한다.

