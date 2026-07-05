---
name: skill-creator
description: 새로운 Claude Code 스킬(SKILL.md)을 만들 때 사용. 사용자가 "스킬 만들어줘", "skill 생성", "SKILL.md 작성" 등을 요청하면 호출. Use when the user wants to create, scaffold, or write a new Claude Code skill (SKILL.md).
---

# Skill Creator

Claude Code 스킬을 올바른 형식으로 생성하는 스킬.

## 1. 요구사항 파악

스킬을 만들기 전에 다음을 확인한다 (불명확하면 사용자에게 질문):

- **목적**: 이 스킬이 해결하는 문제는 무엇인가?
- **트리거**: 어떤 상황/요청에서 발동해야 하는가?
- **범위**: 개인용(`~/.claude/skills/`)인가 프로젝트용(`.claude/skills/`)인가?
  - 프로젝트용은 git으로 팀과 공유됨. 원격 세션에서는 프로젝트용이 아니면 소실되므로 기본값은 프로젝트용.

## 2. 디렉토리 구조

```
.claude/skills/
└── <skill-name>/
    ├── SKILL.md          # 필수. 스킬 본체
    ├── references/       # 선택. 상세 참조 문서 (본문이 길어질 때 분리)
    └── scripts/          # 선택. 스킬이 사용하는 실행 스크립트
```

- `<skill-name>`: 소문자 kebab-case (예: `deploy-checker`, `api-docs-gen`)
- 디렉토리명과 frontmatter의 `name`은 일치해야 한다.

## 3. SKILL.md 형식

```markdown
---
name: <skill-name>
description: <언제 사용하는지 트리거 중심으로 서술. 1~3문장.>
---

# <스킬 제목>

<Claude가 따를 지시사항 본문>
```

### frontmatter 규칙

- `name`: 필수. kebab-case, 디렉토리명과 동일.
- `description`: 필수. **가장 중요한 필드.** Claude는 이 설명만 보고 스킬 발동 여부를 판단하므로:
  - 무엇을 하는지가 아니라 **언제 쓰는지**를 먼저 쓴다
  - 사용자가 실제로 쓸 법한 표현/키워드를 포함한다 ("Use when the user asks to...")
  - 한국어 프로젝트라도 영어 트리거 문구를 병기하면 매칭이 좋아진다
- `allowed-tools`: 선택. 스킬 실행 시 허용할 도구 제한 (예: `Read, Grep, Glob`).

### 본문 작성 원칙

1. **지시형으로 쓴다**: 본문은 Claude에게 주는 지시서다. "~한다", "~하라" 체로 절차를 명확히.
2. **점진적 공개(progressive disclosure)**: 본문은 핵심 절차만. 긴 참조 자료는 `references/*.md`로 분리하고 본문에서 "필요 시 `references/x.md`를 읽어라"로 연결한다.
3. **검증 단계 포함**: 스킬이 작업을 수행한다면 결과를 확인하는 방법을 마지막 단계로 넣는다.
4. **추측 방지**: 스킬이 다루지 않는 경계 상황에서 어떻게 할지(사용자에게 질문 등)를 명시한다.

## 4. 생성 절차

1. 요구사항 파악 (1번 섹션)
2. 디렉토리 생성: `mkdir -p <scope>/skills/<skill-name>`
3. SKILL.md 작성
4. 검증:
   - frontmatter가 유효한 YAML인가 (`---` 구분자, name/description 존재)
   - name == 디렉토리명
   - description만 읽고 발동 시점을 판단할 수 있는가
5. 프로젝트용이면 커밋 제안. 개인용이면 `~/.claude/skills/`에 배치되었는지 확인.
6. 사용자에게 스킬 이름, 위치, 트리거 방법(자동 매칭 또는 `/<skill-name>`)을 보고한다.
