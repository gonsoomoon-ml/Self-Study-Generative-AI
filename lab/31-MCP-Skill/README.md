# Skills over MCP — 기능 조사

> 조사일: 2026-11-28 · 출발점: [demo-prd.md](demo-prd.md) (AI Times 기사, 2026-11-27) · 플러그인·데모 아이디어: [ideas.md](ideas.md)

## 요약

- **발표 내용:** 이제 MCP 서버가 도구(tool)와 함께 **스킬(skill)**도 제공할 수 있습니다. 스킬은 도구를 어떤 순서로 어떻게 쓰는지 적어 둔 작업 지침입니다. Claude와 Claude Code에서 public beta로 열렸습니다 (Anthropic 블로그, 2026-11-24).
- **핵심 동작:** 연결할 때는 스킬의 이름과 설명(metadata)만 받습니다. 실제 지침인 `SKILL.md` 본문은 필요할 때 불러오므로 컨텍스트를 적게 씁니다. 스킬은 서버와 함께 업데이트되어 사용자가 따로 설치할 것이 없습니다.
- **함께 발표된 기능:** Tasks(오래 걸리는 작업을 백그라운드에서 실행)와 Elicitation(작업 도중 사용자에게 입력이나 승인을 요청)은 정식 출시(GA)입니다. File Uploads(파일을 컨텍스트를 거치지 않고 서버로 전송)는 곧 출시됩니다.
- **사용 가능 범위:** Pro, Max, Ultra 요금제는 기본으로 켜져 있습니다. Team은 관리자가 켜야 하고, Enterprise는 "coming soon"입니다.

---

## 1. 전체 구조: 서버가 제공하는 세 가지

```
┌──────────────── Claude / Claude Code (Host) ────────────────┐
│                                                              │
│   Model context                                              │
│   ┌──────────────────────────────────────────────┐           │
│   │ skill metadata (name + description)  ← 항상   │           │
│   │ SKILL.md 본문                         ← 필요할 때│          │
│   └──────────────────────────────────────────────┘           │
└───────┬──────────────────┬──────────────────┬────────────────┘
        │ skills/list      │ tools/call       │ resources/read
        │ skills/get       │                  │
        ▼                  ▼                  ▼
┌──────────────────────── MCP Server ─────────────────────────┐
│  Skills  = 작업 방법 (how)    예: "스토어 디자인 절차"            │
│  Tools   = 할 수 있는 일 (what) 예: create_product, update_theme │
│  Resources = 파일과 데이터    예: skill://.../templates/*        │
└──────────────────────────────────────────────────────────────┘
```

- 공식 블로그의 설명: 도구의 이름과 설명은 서버가 *무엇을* 할 수 있는지만 알려 주고, 특정 작업을 *어떻게* 처리하는지는 알려 주지 않습니다. 그 빈자리를 스킬이 채웁니다.
- 스킬을 먼저 제공하는 파트너는 Shopify, HubSpot, Atlassian, Carta(곧 제공)입니다.

## 2. 스킬 로딩 흐름

확장 ID는 `io.modelcontextprotocol/skills`이고, protocol 2026-07-28 이상에서 동작합니다.

```
Host (Claude)                                  MCP Server
     │                                               │
     │ ① server/discover: capabilities 요청           │
     │──────────────────────────────────────────────▶│
     │   extensions: {"io.modelcontextprotocol/      │
     │     skills": {"directoryRead": true}}         │
     │◀──────────────────────────────────────────────│
     │                                               │
     │ ② skills/list: 스킬 목록 요청                  │
     │──────────────────────────────────────────────▶│
     │   [{uri: skill://code-review/SKILL.md,        │
     │     frontmatter: {name, description},         │
     │     resources: [{uri, digest, size}]}]        │
     │◀──────────────────────────────────────────────│
     │   ※ 이 단계에서는 파일 본문을 받지 않음 (MUST NOT)    │
     │                                               │
     │ ③ 모델이 이름과 설명을 보고 스킬 선택              │
     │   (또는 사용자가 /server:skill 입력)             │
     │ ④ 필요하면 사용자 승인 받기                       │
     │                                               │
     │ ⑤ resources/read: SKILL.md 요청               │
     │──────────────────────────────────────────────▶│
     │◀──────────────────────────────────────────────│
     │ ⑥ size, sha256 digest, frontmatter 검증        │
     │ ⑦ 서버 출처 태그를 붙여 컨텍스트에 로드            │
     │                                               │
     │ ⑧ 스킬이 가리키는 보조 파일(templates/ 등)을        │
     │   필요할 때 resources/read로 요청하고 같은 방식으로 검증 │
     │──────────────────────────────────────────────▶│
```

스펙의 주요 규칙:

| 항목 | 규칙 |
|---|---|
| 형식 | Agent Skills 표준을 따릅니다. 디렉터리 루트에 `SKILL.md`가 있고, YAML frontmatter에 `name`과 `description`이 필수입니다. |
| URI | `skill://<skill-path>/<file-path>` 형식을 권장합니다(SHOULD). |
| 크기 | 스킬 하나에 파일 512개, 16 MiB 이하를 권장합니다(SHOULD NOT exceed). |
| 업데이트 | version 필드는 없습니다. `ttlMs`와 `cacheScope`는 신선도 힌트일 뿐입니다. digest 집합이 바뀌면 이전 승인이 취소되고 다시 승인을 받습니다. |
| 보안 | 스킬 내용은 untrusted로 다룹니다. MCP에서 온 스킬의 `allowed-tools`는 사용자가 명시적으로 승인하지 않는 한 무시합니다. 다른 서버의 파일을 읽으려면 호출마다 승인을 받습니다. |
| 알림 | 확인한 범위에는 `list_changed` 같은 push 알림이 없습니다. 변경은 `skills/get`을 다시 호출해서 알아냅니다. |

## 3. Claude Code에서 쓰는 방법

```
서버 이름 "docs" + 스킬 "pdf"
        │
        ▼
  /docs:pdf report.pdf       ← 명령으로 직접 실행
  "PDF 정리해줘"               ← 또는 모델이 자동으로 선택
        │
        ▼
  권한 규칙:  Skill(mcp__docs__*)   → allow / ask / deny
             Skill(docs:pdf)       → 스킬 하나만 차단
  관리 설정:  disableDirectMcpSkills, disableClaudeAiConnectors
```

- Claude Code v2.1.331 이상이 필요합니다. 서버 하나당 스킬은 최대 100개까지 표시됩니다.
- connector 서버는 `claude_ai_<Name>:skill` 형식의 접두사가 붙습니다.

## 4. Tasks (GA): 오래 걸리는 작업

```
tools/call ──▶ Server가 resultType:"task"로 응답 {taskId, ttlMs, pollIntervalMs}
                 │
                 ▼
            ┌─────────┐  tasks/get으로 상태 확인 (polling이 기본, notifications/tasks는 선택)
            │ working │◀──────────────┐
            └────┬────┘               │ tasks/update로 inputResponses 전달
                 │                    │
                 ├──▶ input_required ─┘   (여기서 Elicitation과 연결됨)
                 │
                 ├──▶ completed  → result
                 ├──▶ failed     → error
                 └──▶ cancelled  ← tasks/cancel 호출 (cooperative 방식)
```

예시로 ZoomInfo가 Tasks로 계정과 연락처를 깊게 조사합니다. 작업이 도는 동안 Claude는 다른 일을 계속합니다.

## 5. Elicitation (GA): 작업 도중 사용자에게 묻기

```
Server ── elicitation/create ──▶ Host ──▶ 사용자 다이얼로그
            │                                │
            ├─ form mode: JSON schema 입력 폼  │  accept / decline / cancel
            └─ url mode : 외부 링크 열기       │
                          (비밀번호, 토큰, 결제 정보는 여기로만)
Server ◀──────────── inputResponses ─────────┘
```

- 스펙은 form mode로 비밀번호, API key, 결제 정보를 요청하는 것을 금지합니다(MUST NOT). 이런 정보는 URL mode로만 받습니다.
- 예시:
  - Supabase: 유료 프로젝트를 만들거나 위험한 SQL을 실행하기 전에 확인합니다.
  - Railway: 서비스를 삭제하기 전에 묻습니다.
  - GitHub: 저장소를 삭제하기 전에 사용자가 저장소 이름을 직접 입력합니다.

## 출처

- AI Times 기사: https://www.aitimes.com/news/articleView.html?idxno=217847
- Anthropic 공식 블로그: https://claude.com/resources/articles/skills-over-mcp-tasks-and-more
- Skills 스펙 개요: https://modelcontextprotocol.io/extensions/skills/overview
- Skills 스펙 본문: https://github.com/modelcontextprotocol/ext-skills (`specification/beta/skills.mdx`)
- Tasks 스펙: https://modelcontextprotocol.io/extensions/tasks/overview
- Elicitation 스펙: https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation
- Claude Code 문서: https://code.claude.com/docs/en/mcp

## 검증되지 않은 부분

- Claude Code 문서의 "MCP tasks for server authors" 절은 페이지가 길어서 요약본으로만 확인했습니다. 4번 Tasks 그림은 MCP Tasks 스펙을 기준으로 그렸지만, Claude Code 쪽 세부 수치(taskId 최대 128자, poll 간격 250–30000ms)는 원문 확인이 필요합니다.
- 스킬 형식의 원본인 Agent Skills 스펙(agentskills.io)과 SEP-2640은 읽지 않았습니다.
