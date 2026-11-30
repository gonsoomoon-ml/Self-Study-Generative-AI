# Skills over MCP — 플러그인·데모 아이디어

> 정리: 2026-11-28 ~ 30 · 출발점: [demo-prd.md](demo-prd.md)의 Goal ("재사용할 수 있는 도구로 만들 수 있을까?") · 기능 조사: [README.md](README.md)
>
> 상태: **아이디어 단계**입니다. 아직 아무것도 만들지 않았습니다. 다음 단계는 아래 "추천"에 있습니다.

## 요약

| | 아이디어 | 한 줄 요약 | 크기 |
|---|---|---|---|
| 1 | `mcp-skill-server` (만드는 쪽) | 기존 `SKILL.md` 폴더를 MCP 서버로 만들어 줍니다. 템플릿, 스펙 검사, Claude Code 확인까지 | 중간 |
| 2 | `mcp-skill-check` (검사하는 쪽) | 남의 MCP 서버가 제공하는 스킬을 받아 미리 검사합니다. 스펙, 위험 신호, 컨텍스트 비용, 변경 감지 | 중간 |
| 3 | claude-extensions를 MCP로 배포 | 플러그인 설치 대신 서버 주소 하나로 스킬을 받고, 고치면 자동 반영 | 중간 |
| A | 거버넌스 허브가 MCP 스킬도 관리 | 팀별로 "이 서버의 tool은 허용, skill은 차단"을 정합니다 | 작음 (기존 시제품 확장) |
| B | 호스팅 허브 카탈로그에 사용법 스킬 | 개발자가 카탈로그를 쓸 때 쓰는 법도 함께 받습니다 | 중간 (C가 전제) |
| C | AWS 위에서 스킬이 Claude까지 오는지 확인 | AgentCore Runtime과 Gateway를 거치면서 스킬이 살아남는지 봅니다 | 짧은 실험 |
| D | Strands Agent SOP를 스킬로 제공 | AWS 오픈소스에 기여합니다. SOP를 Claude가 알아서 고르게 됩니다 | 작음 (로컬에서 가능) |

- **1~3**은 MCP 스킬 서버를 만들고, 검사하고, 배포하는 범용 도구입니다.
- **A~D**는 이미 하고 있는 일(AI Governance Hub, AI 에이전트 호스팅 허브, 고객의 AgentCore 구성, AWS 오픈소스)에 Skills over MCP를 붙이는 아이디어입니다.
- **추천은 C부터**입니다(아래 "추천").

---

## 1. `mcp-skill-server`: 스킬 폴더를 MCP 서버로

스킬 폴더를 넣으면 서버 코드가 생기고, 스펙 검사를 통과하고, Claude Code에서 `/서버:스킬`이 실제로 뜨는지까지 확인합니다.

```
 입력                          mcp-skill-server 플러그인                    결과
┌──────────────┐  ① 폴더 읽기  ┌─────────────────────────────┐
│ 내 스킬 폴더     │────────────▶│ ② 서버 코드 만들기 (템플릿)       │
│ deck-mindset/│             │    TS SDK v2.4 ext/skills   │
│  └ SKILL.md  │             │    또는 FastMCP 4.2          │
└──────────────┘             └──────────────┬──────────────┘
                                            ▼
                             ┌─────────────────────────────┐  실패
                             │ ③ 스펙 검사 (check)            │─────▶ 고칠 곳 목록
                             └──────────────┬──────────────┘
                                            │ 통과
                                            ▼
                             ┌─────────────────────────────┐
                             │ ④ 로컬 실행 + Claude Code 연결  │
                             │    claude mcp add ...       │
                             └──────────────┬──────────────┘
                                            ▼
                             ┌─────────────────────────────┐   ┌──────────────┐
                             │ ⑤ 실제 동작 확인               │──▶│ 돌아가는        │
                             │    /ext:deck-mindset 뜨는가   │   │ MCP 서버       │
                             │    본문이 필요할 때만 읽히는가     │   └──────────────┘
                             └─────────────────────────────┘
```

플러그인 구성은 repo의 다른 플러그인처럼 규칙(mindset)과 만들기(build)로 나눕니다.

```
plugins/mcp-skill-server/
└── skills/
    ├── mcp-skill-mindset/     ← 서버에 실을 좋은 스킬이란 (description, tool 이름 참조, 본문은 짧게)
    └── mcp-skill-build/       ← ②~⑤ 절차
        ├── templates/server-ts/, server-fastmcp/
        └── scripts/check.py   ← ③ 스펙 검사기
```

③ 검사기가 보는 것:

| 단계 | 항목 | 근거 |
|---|---|---|
| 파일 검사 | 루트에 `SKILL.md`, frontmatter의 `name`과 `description`, name과 폴더 이름 일치, 파일 512개·16 MiB 이하 | MCP Skills 스펙 |
| 파일 검사 | 비밀 값(key 모양 문자열) 없음 | 제안 |
| 서버 응답 검사 | `server/discover`에 skills 확장 선언, `skills/list` 응답, 파일마다 sha256 digest와 size 일치 | MCP Skills 스펙 |
| 서버 응답 검사 | `SKILL.md`가 부르는 tool 이름이 `tools/list`에 실제로 있는가 | 제안 (스펙에는 스킬과 tool을 잇는 장치가 없음) |

## 2. `mcp-skill-check`: 남의 서버를 들여다보는 검사기

검사기가 MCP client 역할을 합니다. Claude와 달리 모든 파일을 미리 읽어서 검사합니다.

```
  mcp-skill-check                                  검사 대상 MCP 서버
 ┌────────────────────┐ ① server/discover 요청    ┌──────────────────────┐
 │                    │───────────────────────▶│ skills 확장 선언?        │
 │                    │ ② skills/list 요청        │ 목록 + 파일 manifest     │
 │                    │───────────────────────▶│ (uri, digest, size)  │
 │                    │ ③ 파일마다 resources/read │ 파일 본문               │
 │                    │───────────────────────▶│                      │
 │ ④ 검증               │                        └──────────────────────┘
 │ ⑤ 보고서 출력          │──────▶ report.md + skills.lock (승인 기록)
 └────────────────────┘
```

검사 항목:

| 묶음 | 항목 | 근거 |
|---|---|---|
| A. 스펙 준수 | `SKILL.md`와 frontmatter, name과 폴더 이름, 512 파일·16 MiB, digest와 size | MCP Skills 스펙 |
| B. 위험 신호 | 스크립트 파일 포함(실행하려면 승인 필요), `allowed-tools` 선언(host는 무시해야 함) | MCP Skills 스펙 |
| B. 위험 신호 | 외부 URL과 다른 서버 참조, "이전 지시 무시" 같은 문구 | 제안 (경험적 검사) |
| C. 컨텍스트 비용 | 항상 들어가는 양(이름 + 설명)과 필요할 때 들어가는 양(본문, 보조 파일) | 제안 ("필요할 때만 불러온다"를 숫자로 보여 줌) |

변경 감지: 승인한 뒤 서버가 바뀌면 diff를 보여 줍니다.

```
  1주차: 검사 → 승인                      3주차: 다시 검사
 ┌──────────────────────┐            ┌──────────────────────┐
 │ skills.lock          │   비교       │ 지금 서버 상태            │
 │  SKILL.md  sha256:aa │◀──────────▶│  SKILL.md  sha256:aa │  ✅ 같음
 │  checklist sha256:bb │            │  checklist sha256:cc │  ⚠ 바뀜
 │                      │            │  run.sh    (새 파일)   │  ⚠ 추가
 └──────────────────────┘            └──────────────────────┘
                                                │
                                                ▼
                                  "바뀐 파일 2개: 다시 승인이 필요합니다" + diff
```

스펙도 같은 규칙을 둡니다. 파일 묶음(uri와 digest)이 바뀌면 이전 승인이 무효가 됩니다. Claude Code가 "Allow this version"을 다시 묻는 이유입니다.

**한계:** 위험 신호 검사는 문구를 찾는 수준이라 교묘하게 쓴 지시까지 잡지는 못합니다. 인증(OAuth)이 걸린 서버에 붙는 방법은 아직 설계하지 않았습니다.

## 3. claude-extensions를 MCP로 배포

```
 지금: 플러그인 설치
  나 ──push──▶ GitHub (marketplace) ──/plugin install──▶ 동료 PC 에 파일 복사본
                                      (내가 고치면 동료가 다시 update)

 3번: Skills over MCP
  나 ──배포──▶ MCP 서버 (한 곳) ◀──서버 주소 1개 등록── 동료 Claude
                    │ ① 이름과 설명만 보냄
                    │ ② 필요할 때 SKILL.md 본문 보냄
                    ▼
               고치면 다음 사용 때 새 버전 (승인 창 한 번)
```

| claude-extensions 구성 | MCP로 옮기기 | 이유 |
|---|---|---|
| `deck-mindset`, `infographic-mindset` | ✅ 잘 맞음 | 마크다운 규칙만 있습니다. |
| `deck-web`, `demo-video` 등 스크립트가 있는 스킬 | ❓ 확인 필요 | 스크립트 파일은 받아도, 동료 PC에서 실행되는지는 확인하지 못했습니다. |
| `concise-response` (hook) | ❌ 안 됨 | MCP는 스킬만 나르고 hook과 명령(command)은 나르지 못합니다. |

**대신 생기는 일:** 서버를 직접 운영해야 하고(호스팅, 인증, 비용), 서버가 멈추면 동료도 그 스킬을 쓸 수 없습니다.

---

## A. 거버넌스 허브가 MCP 스킬도 관리

```
 Hub 팀 정책                    LLM gateway                직원 PC (Claude Code)
┌───────────────────┐ resolve ┌───────────────┐ 5분마다   ┌─────────────────────────┐
│ 영업팀:             │───────▶│ 허용된 키만 통과   │────────▶│ managed settings        │
│  docs 서버 tool 허용 │        │ (8개 → 9개)     │         │ deny Skill(mcp__docs__*) │
│  docs 서버 skill 차단│        └───────────────┘         │ → /docs:pdf 가 안 보임     │
└───────────────────┘                                    └─────────────────────────┘
```

- **근거:**
  - `ai-governance-hub`는 이미 `permissions`(deny)와 `managedMcpServers`를 내려보냅니다(README "Hub 와 게이트웨이가 주고받는 것").
  - Claude Code 문서에 `Skill(mcp__docs__*)` 권한 규칙과 `disableDirectMcpSkills` 관리 설정이 있습니다.
- **할 일:**
  - 정책 화면에 스킬 허용/차단 칸을 추가합니다.
  - 게이트웨이의 허용 키 목록에 `disableDirectMcpSkills`를 추가합니다. README에 "그 밖의 키는 게이트웨이가 버립니다"라고 되어 있습니다.
- **실용성:** "외부 서버가 직원의 Claude에 지침을 넣을 수 있는데, 어떻게 통제하나요?"라는 고객 질문에 답합니다.
- **확인할 점:** 이 규칙이 managed settings로 내려갔을 때 실제로 적용되는지.

## B. 호스팅 허브 카탈로그에 사용법 스킬

```
 개발자 Claude Code ──검색──▶ Registry MCP endpoint   (AWS 관리형이라 스킬을 붙일 수 없음)
          │
          └──스킬──▶ 허브 스킬 서버 (새로 만듦)
                      ├ "승인된 에이전트를 찾아 tool gateway 로 부르기"
                      └ "호스팅 신청: agent.json 규칙, publish.sh 쓰는 법"
```

- **근거:** 2026-11-23에 Claude Code가 Registry MCP endpoint로 `parts-tools`를 찾았습니다(`agent-hosting-hub`의 `platform_team/dev_access/README.md`). 이 endpoint는 AWS가 운영하므로 스킬은 허브가 따로 제공해야 합니다.
- **연결:** 호스팅 심사의 Scan 단계에서, 에이전트와 함께 제출한 스킬을 2번 검사기로 검사할 수 있습니다.
- **전제:** C의 답(AWS 위에서 스킬이 도착하는가).

## C. AWS 위에서 스킬이 Claude까지 오는지 확인

```
                                   server/discover · skills/list 가 도착하나?
 ① Claude Code ─────────────────────────────────────────────▶ 스킬 서버 (로컬)    기준
 ② Claude Code ─ mcp-proxy-for-aws ─▶ AgentCore Runtime ─────▶ 스킬 서버           ?
 ③ Claude Code ─ mcp-proxy-for-aws ─▶ AgentCore Gateway ─▶ Runtime ─▶ 스킬 서버    ?
```

- **근거:**
  - 확장 구현 목록(`ext-skills/docs/implementations.md`, 2026-11-28에 144줄 전체 확인)에 AWS, AgentCore, Strands 항목이 없습니다. LiteLLM은 `skills/list`와 `skills/get`을 upstream 서버로 나눠 보내는 작업이 진행 중입니다(PR #47875).
  - 고객 구성은 보통 ③입니다. 예를 들어 Agentic Text-to-SQL on AWS 프로젝트는 MCP 서버 3개를 AgentCore Gateway 하나에 모으고, Cedar로 `tools/list`를 거릅니다.
  - Gateway는 tool을 모아서 다시 내보내는 구조입니다. 그래서 새 메서드인 `skills/list`를 넘겨주는지 알 수 없습니다.
  - 스킬은 protocol 2026-07-28이 필요한데, AgentCore가 이 버전을 지원하는지도 확인하지 못했습니다.
- **결과물:** 경로별 ○/× 표와, 안 되는 경로의 우회 구성. 고객 답변, 덱 한 장, LinkedIn 글감으로 쓸 수 있습니다.

## D. Strands Agent SOP를 스킬로 제공

```
 지금:   strands-agents-sops mcp ─▶ SOP = MCP prompt ─▶ 사용자가 직접 불러야 함
 바꾸면: strands-agents-sops mcp ─▶ SOP = MCP skill  ─▶ Claude가 설명을 보고 알아서 고름
                                                     서버를 고치면 자동 반영
```

- **근거:**
  - agent-sop README에 "The MCP server exposes SOPs as prompts"라고 되어 있습니다.
  - 열린 이슈 #22(2025-11-26)가 바로 이것을 요청합니다. 사용자가 부르지 않아도 에이전트가 필요할 때 SOP를 쓰게 해 달라는 내용이고, "like Claude skills"라고 적혀 있습니다.
  - 열린 PR #29는 같은 문제를 tool(목록, 읽기)로 풀려는 시도입니다. Skills 확장은 같은 문제의 표준 해법입니다.
- **주의:** 공식 Python SDK는 확장이 병합만 되고 아직 릴리스 전입니다. FastMCP 4.2를 쓰거나 핸들러를 직접 등록해야 합니다.

---

## 어느 것을 고르든 데모에 넣을 측정

```
 연결할 때          스킬 서버 로그:  skills/list                       ← 이름과 설명만
 "덱 만들어줘"       스킬 서버 로그:  resources/read skill://.../SKILL.md ← 이때 처음 본문
 상관없는 질문        스킬 서버 로그:  (없음)                             ← 본문을 읽지 않음
```

서버 로그로 "필요할 때만 불러온다"는 발표 내용을 숫자로 보여 줄 수 있습니다.

## 추천: C부터

- AWS 고객이 AgentCore에 MCP 서버를 올리면 가장 먼저 부딪힐 질문입니다.
- 아직 공개된 답이 없습니다(구현 목록에 AWS 항목 없음).
- 결과에 따라 B가 가능한지, A의 데모를 어떻게 꾸밀지가 정해집니다.
- 작은 스킬 서버 하나와 경로 셋으로 끝나는 짧은 실험입니다. 다만 ②·③은 AgentCore에 실제로 배포해야 해서 AWS 비용과 시간이 조금 듭니다.

## 확인이 필요한 것

| 항목 | 관련 아이디어 |
|---|---|
| TS SDK v2.4 `loadSkills`·`skills.attach`, FastMCP 4.2 `SkillCatalogProvider`의 실제 API (구현 목록에 적힌 이름일 뿐, 돌려 보지 않음) | 1, 3, C, D |
| MCP로 받은 스킬의 스크립트를 Claude Code가 실행하는지 | 3 |
| `Skill(mcp__…)` 권한 규칙과 `disableDirectMcpSkills`가 managed settings에서 적용되는지 | A |
| AgentCore Runtime·Gateway와 `mcp-proxy-for-aws`가 `server/discover`, `skills/list`를 넘기는지, protocol 2026-07-28을 지원하는지 | B, C |

## 출처

- MCP Skills 스펙 개요: https://modelcontextprotocol.io/extensions/skills/overview
- MCP Skills 스펙 본문과 구현 목록: https://github.com/modelcontextprotocol/ext-skills (`specification/beta/skills.mdx`, `docs/implementations.md`)
- Claude Code MCP 문서: https://code.claude.com/docs/en/mcp
- Strands Agent SOP: https://github.com/strands-agents/agent-sop (README, issue #22, PR #29)
- AI Governance Hub, AI 에이전트 호스팅 허브: 각 저장소의 README (2026-11-28에 읽음)
