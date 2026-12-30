# 서술형 채점 AI 플러그인

쓰고 있는 AI에게 말해서 채점 앱의 문제 등록, 채점 관리, 학생 통계를 처리합니다. **Codex, Antigravity, Claude Code**에 설치할 수 있고, claude.ai에도 연결됩니다.

- 채점 앱: https://free-response-grader-demo.vercel.app
- 연결 주소(MCP): `https://free-response-grader-demo.vercel.app/api/mcp`

이 저장소에는 연결 주소와 사용 안내만 있고 암호는 없습니다.

## 먼저: 받은 암호 확인하기

로그인할 때 넣는 암호에 따라 할 수 있는 일이 다릅니다. 어느 AI를 써도 같습니다.

| 넣는 것 | 할 수 있는 일 |
|---|---|
| 앱 암호 | 모든 일. 학생 이름, 답안, 성적까지 |
| 동료용 키 | 문제 등록과 오늘 할당만 |

앱 암호로 연결하면 물어본 학생의 이름과 성적이 그 AI 회사(OpenAI, Google, Anthropic)로 전달됩니다.

## 설치하기

내가 쓰는 프로그램 하나만 따라 하면 됩니다.

### Codex

1. 터미널에서 차례로 실행합니다.

   ```
   codex plugin marketplace add acb0808/free-response-grader-claude
   codex plugin add grader@free-response-grader
   codex mcp login grader
   ```

2. 브라우저가 열리면 이름과 암호를 넣습니다.
3. Codex를 새로 엽니다.

플러그인 없이 연결만 하려면 앞의 두 줄 대신 `codex mcp add grader --url https://free-response-grader-demo.vercel.app/api/mcp`를 실행합니다.

### Antigravity

**명령으로 설치하기** (Antigravity CLI가 있을 때)

```
agy plugin install https://github.com/acb0808/free-response-grader-claude
```

**설정 파일로 연결하기** (앱이나 IDE만 쓸 때)

1. MCP 서버 화면에서 설정 파일을 엽니다. IDE는 에이전트 창의 `…` > MCP Servers > Manage MCP Servers > View raw config입니다. 파일은 `~/.gemini/config/mcp_config.json`이고, Windows에서는 사용자 폴더 안의 `.gemini\config\mcp_config.json`입니다.
2. 아래 내용을 넣고 저장합니다. 이미 다른 서버가 있으면 `grader` 줄만 더합니다.

   ```json
   {
     "mcpServers": {
       "grader": { "serverUrl": "https://free-response-grader-demo.vercel.app/api/mcp" }
     }
   }
   ```

**로그인하기** (둘 다 필요합니다)

1. MCP 서버 목록을 새로 고치고 `grader`의 **Authenticate**를 누릅니다.
2. 브라우저에서 이름과 암호를 넣습니다.
3. 코드가 나오면 복사해 Antigravity에 붙여 넣습니다.

메뉴 이름은 버전에 따라 조금 다를 수 있습니다.

### Claude Code

1. 터미널에서 차례로 실행합니다.

   ```
   claude plugin marketplace add acb0808/free-response-grader-claude
   claude plugin install grader@free-response-grader
   ```

2. Claude Code를 새로 열고 `/mcp`를 입력한 뒤 `grader`를 골라 로그인합니다.

전에 `claude mcp add`로 연결했다면 `claude mcp remove --scope user grader`로 먼저 지웁니다.

### claude.ai와 Claude 앱

claude.ai 설정의 **커넥터**에서 커스텀 커넥터를 추가하고 연결 주소를 넣은 뒤 **연결**을 누릅니다. Team이나 Enterprise 요금제에서는 조직 소유자가 먼저 추가해야 할 수 있습니다.

## 잘 됐는지 확인하기

"오늘 할당 보여 줘"라고 말합니다. 앱 암호로 로그인했다면 "학생 목록 보여 줘"도 됩니다.

## 이렇게 말하면 됩니다

- "이 PDF의 문제 5개를 '12월 30일 고2' 폴더에 등록해 줘. 해설과 채점 기준은 이 파일이야."
- "고2A반에 등차수열 1단계 1~10번을 할당하고 지난 할당은 내려 줘."
- "확인할 답안 정리해 줘."
- "김민준 5번 답안 사진 보고 점수가 맞는지 봐 줘."
- "이번 주 반별 득점률하고 가장 많이 깎인 항목 알려 줘."

## 다른 선생님에게 전하기

이 저장소 주소와, 권한에 맞는 암호 하나를 따로 전합니다. 이 저장소는 누구나 볼 수 있으니 암호, 학생 자료, 문제 파일을 올리지 마세요. 암호는 단체 대화방에도 적지 마세요.

## 연결 끊기

- 내 연결: Codex는 `codex mcp logout grader`, Claude Code는 `/mcp`의 `grader`에서 로그아웃합니다. Antigravity는 MCP 서버 목록에서 지웁니다.
- 모든 연결: 앱 암호나 동료용 키를 바꾸면 그것으로 로그인한 연결이 모두 끊깁니다.

## 관리하는 사람에게

주소가 바뀌면 `.mcp.json`(Codex, Claude Code)과 `mcp_config.json`(Antigravity)을 함께 고치고, `.claude-plugin/plugin.json`과 `.antigravity-plugin/plugin.json`의 버전을 올립니다. 일하는 순서는 `skills/grading/SKILL.md`에 있습니다.
