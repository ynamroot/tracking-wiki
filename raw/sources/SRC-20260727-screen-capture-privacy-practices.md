---
id: SRC-20260727-screen-capture-privacy-practices
title: "Screen capture privacy practices: masking defaults and retention limits across session replay tools, with GDPR and PIPA requirements"
status: accepted
source_type: documentation
original_url: ""
submitted_by: "내부 책상 조사(desk research) 회차 — URL 목록을 재조회해 대조"
submitted_at: 2026-07-27
retrieved_at: 2026-07-27
issue_url: "https://github.com/ynamroot/tracking-wiki/issues"
language: en
publisher: "Microsoft, Amplitude, PostHog, Mixpanel, EU(GDPR), 대한민국 국가법령정보"
authors: []
published_at: ""
reliability: primary
content_file: ""
content_sha256: ""
supersedes: []
---

# 화면 캡처 개인정보 보호 관행: 마스킹 기본값과 보존 기한

## Submitter Note

`OQ-010`(화면 증거 기반 검증의 개인정보 마스킹·보존 기한 관행과 규제 요구)를 닫기 위한 내부 책상 조사 회차의 URL 목록이 입력이다. 조사 노트 자체는 시장 사실과 비공개 제품 함의가 섞여 있어 저장하지 않는다 — `AGENTS.md` 공통 규칙에 따른 의도적 배제이며 `content_file`이 비어 있는 이유다.

**제외한 claim**: 조사 노트는 FullStory("Private by Default"), Hotjar(`data-hj-suppress`), LogRocket(`data-private`)의 마스킹 기본값과 세 도구의 보존 기한도 함께 제시했다. 2026-07-27 재조회에서 FullStory 문서는 해당 서술을 확인할 수 없었고(제시된 문서는 자동 기본 정책이 아니라 수동 차단 기능을 설명한다), Hotjar 문서는 접근이 막혔으며, 세 도구의 보존 기한 기본값은 1차 자료로 확인되지 않았다. 세 도구 관련 서술은 전부 제외했다. 조사 노트 자신이 저신뢰로 표시했던 항목이며, 이 저장소는 확인되지 않은 claim을 저신뢰 표기로 게재하지 않고 배제한다.

## Research Questions

- 화면을 저장하는 검증·분석 도구는 개인정보를 어떤 기본값으로 가리는가?
- 그 기록을 얼마나 보관하는가?
- 관련 규제(유럽 일반개인정보보호법, 한국 개인정보보호법)는 무엇을 요구하는가?

## Provenance

- 원문 확보 방법: 아래 자료를 2026-07-27에 각각 재조회해 인용 문장을 원문과 대조했다.
  - https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-masking (Microsoft Clarity 마스킹) — 확인 완료
  - https://learn.microsoft.com/en-us/clarity/faq (Microsoft Clarity 보존 기한) — 확인 완료
  - https://amplitude.com/docs/session-replay/manage-privacy-settings-for-session-replay (Amplitude 마스킹 수준) — 확인 완료
  - https://amplitude.com/docs/session-replay/overview (Amplitude 보존 기한) — 확인 완료
  - https://posthog.com/docs/session-replay/privacy (PostHog 입력 마스킹) — 확인 완료
  - https://posthog.com/docs/session-replay/data-retention (PostHog 요금제별 보존 기한) — 확인 완료
  - https://docs.mixpanel.com/docs/session-replay/session-replay-privacy-controls (Mixpanel 마스킹·차단) — 확인 완료
  - https://gdpr-info.eu/art-5-gdpr/ (일반개인정보보호법 제5조) — 확인 완료
  - 개인정보보호법 제3조, 제21조 (국가법령정보 미러, 2026-03-10 기준) — 확인 완료
- 원문 보존 위치: 저작권상 원문을 복제하지 않고 URL, 재조회일, claim 단위 요약만 보존한다.
- 원문과 record의 차이: FullStory·Hotjar·LogRocket 관련 claim과 세 도구의 보존 기한을 전부 제외했다(위 Submitter Note 참고). 조사 노트의 "우리 도구 함의" 절은 비공개 제품 설계라 옮기지 않았다.

## Triage

- 판정: accepted
- 판정자: LLM auto-triage policy-v1
- 판정일: 2026-07-27
- 사유: 벤더 공식 문서와 법령 원문이라 provenance를 재현할 수 있고, `OQ-010` 조사 범위에 직접 해당하며 기존 accepted Source와 중복이 아니다. 확인되지 않은 세 도구 관련 claim은 제외했으므로 `needs-verification` 격리는 필요하지 않다.

## Extracted Content

### 마스킹 기본값 — 클라이언트에서 억제한다

- **Microsoft Clarity**: "Clarity masks sensitive content on your website by default and never captures anything that is masked or sent over the wire." 마스킹 모드는 Strict(전체 마스킹), Balanced(숫자·이메일 등 민감 콘텐츠만), Relaxed(콘텐츠 마스킹 없음) 세 가지이고 "By default, the masking mode is set to Balanced."다. 모드와 무관하게 항상 가려지는 것이 있다 — "Content in the input boxes is masked in all modes and can't be customized." 드롭다운 메뉴도 모든 모드에서 가려진다. 정책 변경은 소급되지 않는다 — "Masking changes can't be applied retroactively."
- **Amplitude Session Replay**: 마스킹 수준은 Conservative(모든 텍스트·입력창), Medium(모든 입력창과 텍스트 입력), Light(비밀번호·카드번호 등 민감 입력만) 셋이고 Medium이 기본이다. 다만 HTML 속성값은 어느 수준에서도 가려지지 않는다 — "Session Replay masking applies to text content and form inputs, but doesn't mask HTML attribute values. Attributes such as `alt`, `title`, `placeholder`, `aria-label`, `value`, and custom `data-*` attributes remain visible in replays even when you enable masking."
- **PostHog**: "As any input element is highly likely to contain sensitive text such as email or password, we mask these by default."
- **Mixpanel**: "By default, Mixpanel masks and/or blocks the most common elements that contain content like input text, non-input text, images, and videos." 일부 입력 형식은 설정으로 되돌릴 수 없다 — "Certain input types are always masked regardless of your configuration settings. This is a security measure that cannot be overridden." 해당 형식은 `type="password"`, `type="email"`, `type="tel"`, `type="hidden"`, 비어 있지 않은 `autocomplete` 속성을 가진 입력, `data-rr-is-password` 속성을 가진 입력이다. 억제가 일어나는 위치도 명시한다 — "Masked data is suppressed client-side, meaning it is not collected in its original form by Mixpanel's SDK, and the data is not stored on Mixpanel servers."

### 보존 기한 — 30일에서 5년까지, 요금제에 달렸다

- **Microsoft Clarity**: "Clarity retains recordings for 30 days from the time of recording. However, Favorite recordings and randomly selected sample of recordings are retained for up to 9 months." 라벨과 히트맵도 최대 9개월이다.
- **Amplitude**: "Amplitude retains raw replay data for 30 days from the date of ingestion." 추가 구매 시 늘릴 수 있다 — "If you purchase extra session volume, Amplitude retains raw replay data for up to 12 months from the date of ingestion." 최대치는 12개월이며, 더 엄격한 정책이 필요하면 지원팀에 요청해 30일로 되돌릴 수 있다.
- **PostHog**: 요금제별로 Free 최대 30일, Pay-as-you-go 최대 90일, Boost·Scale 최대 1년, Enterprise 최대 5년이다. 변경은 소급되지 않는다 — "The new retention period only affects recordings captured from that point forward – existing recordings keep their original retention period."

### 규제 요구

- **유럽 일반개인정보보호법(GDPR) 제5조 제1항**: (c) 개인정보는 처리 목적에 비추어 "adequate, relevant and limited to what is necessary in relation to the purposes for which they are" 처리돼야 한다(데이터 최소화). (e) 정보주체를 식별할 수 있는 형태로는 "no longer than is necessary" 보관돼야 한다(저장 제한).
- **한국 개인정보보호법 제3조**: ① "개인정보처리자는 개인정보의 처리 목적을 명확하게 하여야 하고 그 목적에 필요한 범위에서 최소한의 개인정보만을 적법하고 정당하게 수집하여야 한다." ⑥ "개인정보처리자는 정보주체의 사생활 침해를 최소화하는 방법으로 개인정보를 처리하여야 한다." ⑦ 익명처리로 목적을 달성할 수 있으면 익명으로, 익명으로 목적을 달성할 수 없으면 가명으로 처리되도록 하여야 한다.
- **한국 개인정보보호법 제21조**: ① "보유기간의 경과, 개인정보의 처리 목적 달성, 가명정보의 처리 기간 경과 등 그 개인정보가 불필요하게 되었을 때에는 지체 없이 그 개인정보를 파기하여야 한다." ② 파기할 때에는 "복구 또는 재생되지 아니하도록 조치하여야 한다."

## Revision Notes

- 2026-07-27: 내부 책상 조사 회차의 URL 목록을 재조회해 Source record를 만들었다. 재조회에서 확인되지 않은 FullStory·Hotjar·LogRocket 관련 claim과 세 도구의 보존 기한은 전부 제외했다.
