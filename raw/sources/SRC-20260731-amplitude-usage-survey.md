---
id: SRC-20260731-amplitude-usage-survey
title: "내부 담당자 Amplitude 사용 실태 설문 응답"
status: accepted
source_type: dataset
original_url: "https://docs.google.com/spreadsheets/d/16ML6tlr2NW6MFsKcAXwkf_tkNVWWU6_Ch78uRkQ5_Oo/edit?gid=1778537346"
submitted_by: "PO"
submitted_at: 2026-07-31
retrieved_at: 2026-07-31
issue_url: ""
language: ko
publisher: "tracking-wiki internal research"
authors: []
published_at: "2026-07-21"
reliability: primary
content_file: ""
content_sha256: "957c28bab3de8601aece6f6c3d34b203e0f7c34ddd909b1ccc6fab646c00877c"
supersedes: []
---

# 내부 담당자 Amplitude 사용 실태 설문 응답

## Submitter Note

PO가 내부 담당자 대상 Google Forms 응답 CSV를 제출했다. 공개 저장소에는 응답자 식별 가능성이 있는 개별 타임스탬프와 원본 파일 경로를 기록하지 않고, 세 응답의 집계와 응답 범주만 보존한다.

## Research Questions

- `OQ-002` 첫 최소기능제품이 해결할 가장 급한 성과는 무엇인가?
- `OQ-003` 행동데이터 수집 자동화의 가치 제안을 어떤 행동 증거로 검증할 것인가?
- `OQ-004` 현재 계측 구현·검수·재작업에 드는 시간과 비용은 얼마인가?

## Provenance

- 원문: Google Forms 응답이 연결된 Google Sheets와 2026-07-31에 내려받은 CSV.
- 조사 기간: 2026-07-20~2026-07-21.
- 표본: 내부 담당자 3명.
- 원문 보존: 제출자의 로컬 환경과 Google Workspace. 공개 저장소에는 원본 CSV를 복제하지 않는다.
- 무결성: 제출 CSV의 SHA-256은 frontmatter `content_sha256`에 기록했다.
- 익명화: 개별 응답 시각과 담당 서비스명은 공개 record에서 제외했다. 원본의 서비스명 응답 칸은 세 건 모두 비어 있었다.

## Triage

- 판정: `accepted` (`reliability: primary`)
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-31
- 사유: 원문 파일과 해시로 provenance를 재현할 수 있고 조사 범위에 직접 관련되며 exact duplicate가 아니다. 응답자가 직접 작성한 구조화 설문이므로 이 설문 표본에 대해서는 `primary`로 분류한다. 작은 편의표본이므로 다른 조직으로 일반화하지 않는다.

## Extracted Content

### 사용 강도와 데이터 규모

- 3명 모두 Amplitude를 거의 매일 열고, 조직에서 직접 차트를 만드는 사람이 최소 3명 이상이라고 답했다.
- 이벤트 규모는 2명이 약 300개 또는 정확히 모름, 1명이 1,000개 이상이라고 답했다.
- 최근 한 달 실제 사용 비율은 2명이 70% 이상, 1명이 약 3분의 1이라고 답했다.

### 새 이벤트 추가와 품질 확인

- 3명 모두 최근 한 달 안에 새 이벤트를 추가했다.
- 이벤트 정의부터 데이터가 제대로 쌓이는지 확인하기까지 걸린 시간은 3명 모두 당일~2일이었다.
- 소유권은 모두 기획 주도였다. 2명은 개발자가 일부 참여한다고 답했고, 1명은 기획자가 전담한다고 답했다.
- 2명은 잘못 쌓인 이벤트를 한두 번 발견한 적이 있고 가장 최근에는 당일 발견했다고 답했다. 1명은 그런 경험이 없다고 답했다.
- 재작업은 2명이 거의 없음, 1명이 한두 번이라고 답했다.

### 거버넌스와 만족도

- 3명 모두 이벤트 이름·속성 규칙이 문서로 있고 주기적으로 갱신된다고 답했다.
- 미사용 이벤트 정리는 정기 수행 1명, 한 번 수행 1명, 한 번도 하지 않음 1명으로 갈렸다.
- Amplitude Govern은 핵심 기능으로 사용 1명, 가끔 사용 1명, 기능 존재를 몰랐음 1명으로 갈렸다.
- 5점 척도 평균은 현재 관리 만족 3.67, 새 이벤트 추가 시간 적절성 4.00, 명명·속성 규칙 4.00, 데이터 신뢰 4.33, 미사용 이벤트 누적 우려 2.33이었다. 전체 관리 점수 평균은 3.67이었다.

## Interpretation Boundary

이 설문은 자동화 도구가 큰 비용 절감을 낸다는 직접 증거가 아니다. 이 표본에서는 새 이벤트 추가가 이미 0~2일이고 신뢰도와 규칙 평가도 비교적 높다. 반면 1,000개 이상 이벤트를 가진 응답자는 실제 사용 비율을 약 3분의 1로 보고하고 미사용 이벤트 누적 우려를 가장 높게 평가했다. 이는 데이터 규모가 커질수록 정리·가시성 문제가 커질 가능성을 보여주는 신호지만 표본 1건이라 일반화할 수 없다.

