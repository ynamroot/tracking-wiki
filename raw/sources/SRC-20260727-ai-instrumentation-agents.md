---
id: SRC-20260727-ai-instrumentation-agents
title: "AI instrumentation agents compared: Amplitude MCP skills and PR agent, PostHog Wizard, Segment Auto-Instrumentation"
status: accepted
source_type: documentation
original_url: ""
submitted_by: "내부 책상 조사(desk research) 회차 — URL을 재조회해 대조"
submitted_at: 2026-07-27
retrieved_at: 2026-07-27
issue_url: "https://github.com/ynamroot/tracking-wiki/issues"
language: en
publisher: "Amplitude, PostHog, Twilio Segment"
authors: []
published_at: ""
reliability: primary
content_file: ""
content_sha256: ""
supersedes: []
---

# 인공지능 계측 에이전트 비교

## Submitter Note

`OQ-012`(Amplitude의 인공지능 기반 계측 에이전트의 실제 운영 정확도와 자율 순회 대비 경쟁·보완 지점)를 좁히기 위한 내부 책상 조사 회차의 URL 목록이 입력이다. 조사 노트 자체는 비공개 제품 함의가 섞여 있어 저장하지 않는다.

**제외한 claim 3건**:
1. 조사 노트는 Amplitude 기술을 "코드에 넣을 정확한 삽입 위치(exact insertion points in your code)를 출력한다"고 인용했으나, 2026-07-27 재조회에서 해당 문구를 공식 저장소 설명에서 확인할 수 없어 제외했다.
2. 조사 노트는 PR 에이전트가 "신뢰도가 높은 이벤트만 자동 추가하고 낮은 것은 설명과 함께 따로 제시한다"고 인용했으나, 해당 블로그 글 재조회에서 확인되지 않아 제외했다.
3. 조사 노트는 개인 블로그의 주관적 체감 수치("Amplitude 인공지능 기능 전반이 40% 도움, 10%만 정말 잘 됨")를 언급하면서 스스로 "계측 정확도 지표가 아니므로 오용 금지"라고 표시했다. 이 저장소는 이를 기록하지 않는다.

## Research Questions

- 코드베이스를 읽어 계측을 제안하는 인공지능 도구는 실제로 무엇을 입력으로 받고 무엇을 출력하는가?
- 사람 승인은 어디에 강제돼 있는가?
- 공개된 정확도 수치가 있는가?
- 실행 중 신호를 쓰는 방식과 코드 시점 방식은 무엇이 다른가?

## Provenance

- 원문 확보 방법: 아래 자료를 2026-07-27에 각각 재조회해 인용 문장을 원문과 대조했다.
  - https://github.com/amplitude/mcp-marketplace (Amplitude 스킬 묶음 구성) — 확인 완료
  - https://amplitude.com/blog/custom-pr-agent (Amplitude PR 에이전트, Brian Giori, 2026-03-27) — 확인 완료
  - https://posthog.com/docs/getting-started/install (PostHog 설치 마법사) — 확인 완료
  - https://segment.com/docs/connections/auto-instrumentation/ (Segment 자동 계측) — 확인 완료(직접 조회가 403으로 막혀 검색 색인의 동일 문서 본문으로 대조)
- 원문 보존 위치: 저작권상 원문을 복제하지 않고 URL, 재조회일, claim 단위 요약만 보존한다.
- 원문과 record의 차이: 재조회에서 확인되지 않은 claim 2건과 개인 블로그의 주관적 체감 수치 1건을 제외했다(위 Submitter Note 참고).

## Triage

- 판정: accepted
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-27
- 사유: 벤더 공식 저장소·문서·기술 블로그라 provenance를 재현할 수 있고 `OQ-012` 조사 범위에 직접 해당한다. "정확도 수치가 공개돼 있지 않다"는 부재 확인 자체가 이 조사의 결과이므로 그대로 기록한다.

## Extracted Content

### Amplitude — 코드와 변경분(diff)을 읽는 스킬 묶음

공식 저장소는 다음 스킬을 제공한다고 설명한다.

- `add-analytics-instrumentation`: "End-to-end workflow — reads code, decides what to track, and produces a full instrumentation plan"
- `diff-intake`: "Reads a PR or branch diff and outputs a structured `change_brief` YAML for downstream skills"
- `discover-event-surfaces`: "From a change brief, lists candidate analytics events for PM prioritization"
- `discover-analytics-patterns`: "Maps how analytics is already implemented in the repo (SDK calls, naming, imports)"
- `instrument-events`: "From prioritized event candidates, builds a concrete instrumentation plan and JSON tracking plan"
- `taxonomy`: "Source of truth for event taxonomy generation, data auditing, and governance best practices"

이 스킬들은 Claude Code, Cursor, Codex, Gemini CLI 등 개발 도구 안에서 동작한다고 명시돼 있다.

### Amplitude — PR 에이전트의 사람 승인 강제

2026년 3월 27일 게시된 Amplitude 기술 블로그(저자 Brian Giori)는 코드 변경분을 읽고 계측 코드를 쓰는 PR 에이전트를 설명한다. 에이전트는 "reads the diff, decides what matters, writes the tracking code, validates it compiles, and posts a review—all before the author asks for review"한다. 사람 승인은 구조로 강제된다 — "The agent never pushes directly to the PR branch. Instead, it commits to a separate branch, then posts a PR comment with a one-click merge button." 최종 판단은 사람에게 남는다 — "The human reviews the diff and decides whether the changes land."

### 정확도 — 공개 수치 없음

Amplitude 공식 문서, 저장소, 기술 블로그 어디에도 계측 제안의 정확도를 나타내는 수치나 벤치마크가 없었다. 독립 평가 자료도 확인되지 않았다. 기능이 공개된 시점(2026년 3월)이 최근이라 축적된 독립 검증이 없는 것으로 보인다.

### 경쟁 도구 — 코드 시점과 실행 중 시점

- **PostHog Wizard**(코드 시점): 설치 문서는 "Install PostHog in minutes with our wizard by running this command in your project directory: `npx @posthog/wizard`"라고 안내한다. React, Next.js, Django, Flutter 등 22개 이상의 프레임워크·언어를 지원한다.
- **Segment Auto-Instrumentation**(실행 중 시점): 앱이나 웹사이트에서 발생하는 클릭, 화면 이동, 통신 요청을 상호작용으로 기록하고, 그 상호작용을 조합해 이벤트 규칙을 만들어 배포 없이 게시한다. 계측 코드를 새로 쓰지 않고 이벤트를 만드는 방식이다. 설치는 기존 수집 도구를 Signals 수집 도구로 교체하고 소스 설정에서 기능을 켜는 방식이다. 수집 단계에서 민감한 값은 안전한 자리표시자로 바꾼 뒤 전송한다.

## Revision Notes

- 2026-07-27: 내부 책상 조사 회차의 URL 목록을 재조회해 Source record를 만들었다. 재조회에서 확인되지 않은 인용 2건과 개인 블로그의 주관적 체감 수치 1건을 제외했다.
