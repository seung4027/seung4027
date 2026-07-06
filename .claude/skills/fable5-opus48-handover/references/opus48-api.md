# Opus 4.8 API 레퍼런스 — Fable 5 → 4.8 전환 델타

검증일: 2026-07-06 (Anthropic 공식 API 레퍼런스 대조). 이 파일의 사실은
기억이 아니라 문서 대조로 작성됐다. 사용 시점에 다시 낡았을 수 있으니,
의심스러우면 platform.claude.com/docs 또는 Models API
(`client.models.retrieve("claude-opus-4-8")`)로 재확인하라.

## 0. 정정 이력

| 판 | 오류 | 정정 |
|---|---|---|
| v1 (2026-07-05) | effort 열거에서 `xhigh`, `max` 누락 (3단계로 기술) | 5단계 확정: `low` / `medium` / `high` / `xhigh` / `max` (§2) |
| v2 (2026-07-06) | SKILL.md description 초판의 "캐시 최소 1,024tok" — 이는 일부 구세대 모델(Sonnet 4.5 계열)의 최소치. | **Opus 4.8의 최소 캐시 가능 프리픽스는 4,096 토큰**이다 (§4). 4,096 미만 프리픽스는 에러 없이 조용히 캐시되지 않는다(`cache_creation_input_tokens: 0`). description도 4,096으로 정정 완료 (2026-07-06). |

v1의 effort 누락과 v2의 캐시 수치 오류 모두 "Anthropic 제품 사실은 기억으로
쓰지 않는다"(SKILL.md §2.2) 규칙을 어긴 결과다. 이 파일을 수정할 때는 반드시
공식 문서를 대조하고 이 표에 이력을 남겨라.

## 1. 모델 기본 스펙

| 항목 | 값 |
|---|---|
| 모델 ID | `claude-opus-4-8` (정확히 이 문자열. 날짜 접미사 붙이지 말 것) |
| 컨텍스트 윈도우 | 1M 토큰 (표준 가격, 장문 컨텍스트 프리미엄 없음) |
| 최대 출력 | 128K 토큰 (16K 초과는 스트리밍 필수 — SDK HTTP 타임아웃) |
| 가격 | 입력 $5 / 출력 $25 per MTok |
| 토크나이저 | Opus 4.7과 동일 (Fable 5와도 동일 — 전환 시 토큰 수 거의 불변) |
| 비전 | 고해상도 지원 (장변 2576px, 이미지당 최대 ~4784 토큰) |

## 2. effort — 5단계

`output_config: {effort: ...}` (최상위가 아니라 output_config 내부).
베타 헤더 불필요(GA). 미지정 시 기본 `high`.

| 레벨 | 용도 |
|---|---|
| `max` | 정확성이 비용보다 중요한 최고난도 작업. 과사고(overthinking) 경향 있음 — 맹신 금지 |
| `xhigh` | 코딩·에이전트 작업 대부분의 최적점 (4.7에서 신설, Claude Code 기본값) |
| `high` | 기본값. 지능 민감 작업의 권장 최소선 |
| `medium` | 비용 민감 작업의 절충점 |
| `low` | 단순 분류·조회·지연 민감 작업. 서브에이전트 |

- `xhigh`/`max`에서는 `max_tokens`를 64K 이상으로 — 부족하면 사고 도중 잘린다.
- 4.8은 effort를 전작보다 엄격히 존중한다. `low`에서 복잡 문제에 얕은 추론이
  나오면 프롬프트로 우회하지 말고 effort를 올려라.

## 3. thinking — adaptive 옵트인

- **Opus 4.8은 `thinking` 필드를 생략하면 사고 없이 응답한다.** Fable 5의
  상시 사고를 재현하려면 `thinking: {type: "adaptive"}`를 명시해야 한다.
- `{type: "enabled", budget_tokens: N}` → **400 에러** (4.7부터 완전 제거).
  `budget_tokens`의 대체물은 effort다.
- `{type: "disabled"}`는 4.8에서 허용된다 (Fable 5에서는 400이었음 — 방향 주의).
- `display` 기본값은 `"omitted"` — thinking 블록은 오지만 텍스트가 빈 문자열.
  추론을 사용자에게 보여주려면 `{type: "adaptive", display: "summarized"}`.
- adaptive는 interleaved thinking을 자동 포함 — 별도 베타 헤더 불필요.

```python
client.messages.create(
    model="claude-opus-4-8",
    max_tokens=64000,
    thinking={"type": "adaptive", "display": "summarized"},
    output_config={"effort": "high"},
    messages=[...],
)
```

## 4. 프롬프트 캐싱

- 프리픽스 매치. 렌더 순서 `tools` → `system` → `messages`. 프리픽스 어디든
  1바이트 변경이면 그 이후 전부 무효.
- **최소 캐시 가능 프리픽스: Opus 4.8은 4,096 토큰** (Fable 5·Sonnet 4.6은
  2,048, Sonnet 4.5 계열은 1,024). 미달 시 에러 없이 조용히 캐시 안 됨.
- 브레이크포인트 최대 4개. `cache_control: {type: "ephemeral"}` (5분 TTL,
  쓰기 1.25×) 또는 `{ttl: "1h"}` (쓰기 2×). 읽기 ~0.1×.
- 검증: `usage.cache_read_input_tokens`가 반복 요청에서 0이면 침묵 무효화
  요인(system 프롬프트 내 timestamp, 미정렬 JSON, 가변 tool 목록)을 의심.
- Opus 4.8 전용: 대화 중간에 `{"role": "system", ...}`를 messages 배열에
  추가 가능 (베타 헤더 불필요) — 최상위 system 수정 없이 운영자 지시를
  주입해 캐시 프리픽스를 보존한다.

## 5. 샘플링 파라미터 — 400 에러

`temperature`, `top_p`, `top_k` 모두 **제거됨 — 전송 시 400** (4.7부터).
Fable 5와 동일한 제약. 대체:
- 결정성 목적이었다면 → `effort: "low"` + 더 조밀한 프롬프트.
- 창의적 분산 목적이었다면 → 프롬프트 지시("여러 방향을 제안한 뒤 선택").

기타 400 요인: 마지막 assistant 턴 prefill (구조화 출력
`output_config.format`으로 대체), 구식 `output_format` 최상위 파라미터
(`output_config.format`으로 이동).

## 6. Fable 5 → 4.8 전환 델타 요약

| 항목 | Fable 5 | Opus 4.8 |
|---|---|---|
| thinking | 상시 on (`disabled` 명시 시 400) | 옵트인 (`adaptive` 명시 필요, `disabled` 허용) |
| 샘플링 파라미터 | 400 | 400 (동일) |
| prefill | 400 | 400 (동일) |
| `refusal` stop_reason | 안전 분류기 상시 작동, fallbacks 파라미터 존재 | 일반 모델 거부만. cyber 등 고위험 주제 세이프가드는 있음 |
| 데이터 보존 요건 | 30일 필수 (ZDR 불가) | 제약 없음 |
| 토크나이저 | 동일 | 동일 |
| 가격 | $10/$50 | $5/$25 |
| 컨텍스트/출력 | 1M / 128K | 1M / 128K (동일) |

## 7. 재검증 경로

- Models API: `GET /v1/models/claude-opus-4-8` → `max_input_tokens`,
  `max_tokens`, `capabilities` (effort·thinking 지원 여부 트리 포함)
- 문서: platform.claude.com/docs/en/about-claude/models/overview.md,
  .../build-with-claude/adaptive-thinking.md, .../effort.md,
  .../prompt-caching.md, .../models/migration-guide.md
