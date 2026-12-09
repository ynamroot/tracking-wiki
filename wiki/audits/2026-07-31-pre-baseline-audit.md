---
title: "Wiki Audit 2026-07-31: Pre-Baseline"
type: audit
status: open
created: 2026-07-31
scope: full
---

# Wiki Audit 2026-07-31: Pre-Baseline

직전 Audit(2026-07-21)은 accepted Source 8건 기준이었고 그 뒤 26건이 추가됐다. 조사 종료 선언 전에 현재 상태로 다시 검사한다. 2026-07-31 baseline 범위 결정(시장·경쟁·기술 지형으로 한정, 고객 증거 수용, 시제품 검증 이관)을 전제로 우선순위를 다시 매긴다.

## Summary

- 검사 범위: accepted Source 34건, knowledge page 63건, index, log, open questions
- 구조 검사: 오류 없음(`Validate-Wiki.ps1` 통과). 깨진 wikilink와 고립 페이지 없음
- 근거 품질: **크게 개선됐다.** 직전 Audit 시점에는 accepted Source 8건이 전부 내부 2차 보고서였으나, 현재 34건 중 다수가 벤더 공식 문서·법령·공개 저장소·논문 등 1차 자료다
- 새 결함 유형: **신규 지식이 기존 페이지에 역방향으로 반영되지 않는 문제**가 반복된다. 2026-07-27 신규 페이지 5건이 만들어질 때 관련 기존 페이지 일부가 갱신되지 않았다
- 제품 결정 차단 요소: 구매자와 자율 순회 정확도는 여전히 미검증이나, baseline 범위 결정으로 각각 이월 가정과 범위 밖 항목이 됐다

## Contradictions

| Severity | Pages | Sources | Finding | Action |
|---|---|---|---|---|
| Medium | `behavioral-data-quality-landscape` | `SRC-20260731-market-size-adjacent-categories` | 고객데이터플랫폼 시장 규모가 29억 달러(CDP Institute 실측)와 97.2억 달러(MarketsandMarkets 추정)로 3배 이상 어긋난다. | 이미 `모순` 절에 세는 대상 차이로 기록했다. 평균내지 않는 현재 처리를 유지한다. |
| Medium | `schema-and-data-contracts` | `SRC-20260724-schema-registry-candidate-comparison`, `SRC-20260727-schema-registry-tco` | Confluent 문서의 Avro 기본 형식·JSON Schema 복잡도 서술이 2026-07-27 재조회에서 확인되지 않았다. | 이미 `모순` 절과 open questions에 기록했다. 제품 판단에 쓰기 전 재확인이 필요하다. |
| Low | `amplitude-data` | Amplitude 공식 문서 | 이벤트 명명 규칙이 Title Case와 snake_case로 엇갈린다. | 어느 쪽이 최신 공식 권장인지 미확인 상태로 유지한다. |

## Stale Claims

직전 Audit이 지목한 가격·경쟁 기능 항목은 그대로 유효하고, 이번에 **새 유형 두 건**이 확인됐다.

| Severity | Page | 문제 | Required Action |
|---|---|---|---|
| **High** | `codegen-and-tracking-plan-workflow` (`confidence: high`, 2026-07-22) | 인공지능 계측 에이전트를 한 번도 언급하지 않는다. 2026-07-27 신설된 지식 페이지는 "자동 계측 제안은 이미 경쟁 영역"이라는 결론을 담는데, 코드 생성 흐름을 다루는 이 페이지가 그 사실을 모른 채 높은 신뢰도를 유지한다. | 신규 지식을 반영하거나 `confidence`를 낮춘다. 의미가 바뀌는 수정이므로 PO 판정을 기다린다. |
| **High** | `validation-layer-model` (`confidence: high`, 2026-07-22) | 화면 증거 계층을 정의하면서 개인정보·마스킹을 한 번도 언급하지 않는다. 2026-07-27 신설된 화면 증거 개인정보 페이지는 입력창 기본 마스킹과 보존 기한이 이 계층의 필수 제약임을 보인다. 요소-이벤트 증거 모델에는 반영됐으나 이 페이지에는 누락됐다. | 같음. 검증 계층의 규제 제약을 반영하거나 신뢰도를 낮춘다. |
| Medium | `tag-audit-and-qa-tools` (2026-07-22) | 합성·봇 트래픽을 사실상 다루지 않고 합성 트래픽 격리 페이지로 가는 링크가 없다. 자동 순회 도구를 다루는 페이지인데 그 도구가 만드는 트래픽 처리를 연결하지 않는다. | 링크와 한 문단을 보탠다. |
| Medium | `pricing-and-packaging` (`confidence: high`, 2026-07-22) | 벤더 가격은 수시로 바뀌는데 9일째 갱신되지 않았고 신뢰도가 높게 유지된다. | 제품 의사결정 직전 재확인. 이미 알려진 항목이다. |
| Medium | `behavioral-data-quality-landscape` | 경쟁 기능 부재 주장이 공개 자료 기준이며 신생·기업 전용 기능은 미조사다. | 직전 Audit과 동일하게 유지한다. |

## Missing Citations

직전 Audit의 3건 중 1건이 해소됐다.

| Page | Claim | 상태 | Required Source |
|---|---|---|---|
| `behavioral-data-practitioners` | 경제적 구매자 후보 | **미해소** — 2026-07-31 baseline 범위 결정으로 이월 가정으로 수용됨(`OQ-001`) | 검증 가능한 고객 인터뷰 |
| `automation-opportunity` | 자율 순회와 요소 지문이 운영 비용을 줄임 | **미해소** — baseline 범위 밖으로 이관됨(`OQ-005`·`OQ-008`) | 시제품 평가와 현업 인수 테스트 |
| `behavioral-data-quality-landscape` | 시장 진입점과 예산 규모 | **부분 해소**(2026-07-31, `OQ-017`) — 시장 규모 절을 신설했고 독립 카테고리 부재를 확정했다. 구매 조직 예산 규모는 남는다 | 유료 구독 자료 또는 고객 인터뷰 |

## Orphan Pages And Broken Links

깨진 링크와 고립 페이지는 없다. 다만 **역방향 링크가 얇은 신규 페이지**가 있다.

| Page | knowledge 페이지에서의 역링크 | 비고 |
|---|---|---|
| `synthetic-traffic-isolation` | 1건 | 태그 감사 도구 쪽에서 연결되지 않는다(위 Stale Claims 참고) |
| `screen-evidence-privacy` | 2건 | 검증 계층 모델에서 연결되지 않는다 |
| `human-approval-queue-patterns` | 2건 | 적정 |
| `behavioral-and-internal-data-fusion` | 2건 | 적정 |
| `ai-analytics-trust` | 2건 | 적정 |
| `ai-instrumentation-agents` | 4건 | 적정 |

## Research Gaps

2026-07-31 baseline 범위 결정을 전제로 다시 매긴 우선순위다. 직전 Audit의 P0 세 건은 모두 성격이 재분류됐다.

| Priority | Question | 상태 | Suggested Source Type |
|---|---|---|---|
| **P0** | `codegen-and-tracking-plan-workflow`와 `validation-layer-model`이 이미 확보한 신규 지식을 반영하지 않은 채 높은 신뢰도를 유지한다 | 이번 Audit 신규. **동결 전 해소 필요** | 새 Source 불필요 — 기존 accepted 페이지 반영 |
| P1 | 구매 조직의 예산 규모 (`OQ-017` 잔여) | 부분 해소 | 유료 구독 자료, 고객 인터뷰 |
| P1 | 경쟁 기능과 가격 정보가 현재도 유효한가 (`OQ-007`) | 부분 해소 | 공식 문서와 가격 페이지 |
| P2 (이월 가정) | 경제적 구매자와 초기 champion (`OQ-001`), 가치 제안 검증 기준 (`OQ-003`), 수동 품질 검사 비용 (`OQ-004`) | baseline 비차단으로 수용 | 검증 가능한 고객 인터뷰 |
| 범위 밖 | 요소 지문 정확도·안전 기준 (`OQ-005`), 평가 데이터셋 (`OQ-008`) | 별도 milestone 이관 | 시제품 평가 데이터셋 |

## Changes Applied

- 없음. 이번 Audit에서 발견한 High 항목 두 건은 모두 페이지의 의미와 신뢰도를 바꾸는 수정이라, 운영 규칙에 따라 직접 고치지 않고 PO 판정을 기다린다.
- 기계적으로 고칠 수 있는 index·링크 오류는 발견되지 않았다.

## 후속 (같은 날 늦게)

**P0 해소.** 지목한 두 페이지를 같은 날 반영했다.

- `validation-layer-model`: 화면 증거 계층의 개인정보 제약을 본문·근거·평가 기준 표에 반영했다. 이 계층만 "못 보는 것"이 두 종류(기술적으로 못 보는 것과 의도적으로 지운 것)라는 구분을 새로 세웠고, HTML 속성값이 마스킹되지 않는 반대 방향 사각지대도 적었다. Source와 `관련 문서`에 화면 증거 개인정보 페이지를 연결했다.
- `codegen-and-tracking-plan-workflow`: "호출 위치는 사람이 정한다"는 전제가 2026년에 부분적으로 깨졌음을 반영했다. 자동 계측 제안이 경쟁 영역이 됐다는 사실과, 그 방식이 코드 변경분만 읽어 이미 배포된 화면의 누락은 구조적으로 못 본다는 능력 경계를 함께 적었다. 미결 질문 절을 `OQ-011`·`OQ-012` 참조로 교체했다.

두 페이지 모두 `confidence: high`를 유지한다 — 신뢰도를 낮추는 대신 누락된 지식을 반영하는 쪽을 택했다.

**검사 기준 드리프트.** 이 Audit은 accepted Source 34건·knowledge page 63건 기준으로 작성됐다. 검사 직후 같은 날 다른 경로로 Source 2건(`SRC-20260731-amplitude-usage-survey`, `SRC-20260731-affiliate-instrumentation-interview`)과 지식 페이지 [[internal-interview-automation-impact|내부 인터뷰로 본 행동데이터 수집 자동화의 임팩트]]가 추가돼 현재는 36건·66건이다. **이 세 건은 이번 Audit의 검사 대상이 아니다.** 다음 검사에서 다뤄야 한다. 특히 다음 두 가지가 확인 대상이다.

- 새 페이지가 `OQ-002`·`OQ-003`·`OQ-004`를 근거로 인용하는데, 이 셋은 2026-07-31 baseline 범위 결정에서 이월 가정으로 수용된 항목이다. 새 자료가 그 수용 판단을 바꾸는지 확인이 필요하다.
- 새 페이지의 `제품 시사점` 절은 첫 대상 고객과 가치 제안을 비교적 구체적으로 서술한다. 조사 종합 산출물에 제품 방향을 싣지 않기로 한 방침과의 경계를 확인해야 한다.

## 조사 종료 조건 대조

`OPERATIONS.md` 7절 기준이다.

| 조건 | 현재 |
|---|---|
| 핵심 고객·문제·대체재·경쟁사·시장·기술 위험 페이지 | 충족. 시장 규모 절이 2026-07-31에 추가되며 마지막 공백이 메워졌다 |
| 주요 주장에 accepted Source 연결 | 충족. 남은 근거 누락 2건은 이월 가정과 범위 밖 항목으로 처리됐다 |
| P0 open question 없음 | **충족**(같은 날 해소). 위 "후속" 절 참고 |
| 최신 Audit의 high-severity 해소 | **충족**(같은 날 해소). 다만 이 Audit 이후 추가된 Source 2건·페이지 1건은 미검사다 |
| PO의 종합 승인 | PO 판단 |
| 제품 초안 논증 최신 판정 | 2026-07-31 결정으로 리서치 종합 범위에서 제외됨 |
