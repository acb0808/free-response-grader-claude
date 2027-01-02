# 서술형 채점 AI 플러그인

쓰고 있는 AI에게 말해서 채점 앱의 문제 등록, 채점 관리, 학생 통계를 처리합니다. **Codex, Antigravity, Claude Code**에 설치할 수 있고, claude.ai와 Gemini에도 연결됩니다.

- 채점 앱: https://free-response-grader-demo.vercel.app
- 연결 주소(MCP): `https://free-response-grader-demo.vercel.app/api/mcp`

이 저장소에는 연결 주소와 사용 안내만 있고 암호는 없습니다.

## 시작하기

명령어를 몰라도 됩니다. 컴퓨터에서 **Codex, Antigravity, Claude Code** 중 쓰는 것을 열고 아래 말을 그대로 보내세요.

```
서술형 채점 앱을 너한테 연결해 줘. https://free-response-grader-demo.vercel.app/ai.txt 를 읽고 거기 적힌 대로 끝까지 해 줘. 나는 컴퓨터를 잘 모르니까 명령어는 네가 직접 실행하고, 내가 할 일만 쉬운 말로 알려 줘.
```

1. AI가 허락을 물으면 허락합니다.
2. 인터넷 창이 열리면 이름과 선생님 암호를 넣고, AI에게 "했어요"라고 말합니다.
3. AI가 끝났다고 하면 프로그램을 껐다 켜고 "오늘 누가 무엇을 풀었는지 보여 줘"라고 말합니다.

암호는 인터넷 창에만 넣고 AI와의 대화에는 적지 마세요.

## 이렇게 말하면 됩니다

- "이 PDF의 문제 5개를 '12월 30일 고2' 폴더에 등록해 줘. 해설과 채점 기준은 이 파일이야."
- "이 문제집을 책에 적힌 번호 그대로 등록해 줘."
- "등록 안 한 문제 보여 줘. 자주 나오는 문제집이면 등록하자."
- "오늘 누가 무슨 문제집 몇 번을 풀었어? 아직 안 낸 학생도 알려 줘."
- "민수랑 서연이는 매주 토요일에 와. 이번 주만 일요일에 온대."
- "겨울방학 특강 클래스를 만들어서 이 학생들을 넣고 특강 날짜는 1월 5일부터 매주 화요일로 해 줘."
- "k가 정수라는 말이 없으면 1점 깎는 걸 공통 채점 규칙으로 넣어 줘."
- "12월 폴더들을 하나로 합쳐 줘."
- "미분법 1~10번으로 시험지를 만들어 줘."
- "12월 5주차 시험지를 QR까지 넣어서 PDF로 만들어 줘."
- "개념을 잘못 알고 있는 학생 정리해 줘."
- "확인할 답안 정리해 줘."
- "김민준 5번 답안 사진 보고 점수가 맞는지 봐 줘."
- "이번 주 클래스별 득점률하고 가장 많이 깎인 항목 알려 줘."
- "김민준이 지난달보다 나아졌는지, 아직도 자주 깎이는 게 뭔지 알려 줘."
- "김민준이 지금까지 낸 답안을 사진까지 모두 모아서 분석해 줘."

누가 무엇을 풀지 미리 정하지 않아도 됩니다. 조교가 학생을 골라 답안을 찍으면 앱이 사진에서 문제집과 번호를 찾습니다. 문제집을 여러 권 풀거나 번호를 건너뛰어도 됩니다. 미리 할 일은 문제집의 문제를 등록하는 것뿐이고, 등록하지 않은 문제는 풀이 과정만 봅니다.

## 선생님만 연결할 수 있습니다

선생님 암호로만 연결됩니다. 조교 암호나 전에 쓰던 동료용 키로는 연결되지 않습니다. 연결하면 문제, 시험지, 답안, 성적을 모두 다룰 수 있고, 물어본 학생의 이름과 성적이 그 AI 회사(OpenAI, Google, Anthropic)로 전달됩니다.

## 다른 선생님에게 전하기

위의 "시작하기"에 있는 말과 선생님 암호를 전합니다. 이 저장소는 누구나 볼 수 있으니 암호, 학생 자료, 문제 파일을 올리지 마세요. 암호는 단체 대화방에도 적지 마세요.

## 직접 설치하기

위 방법이 안 되거나, 일하는 순서 안내까지 담은 플러그인을 쓰고 싶을 때만 봅니다. 위 방법으로 이미 연결했다면 먼저 AI에게 "grader 연결을 지워 줘"라고 말합니다.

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

### Gemini

컴퓨터로 gemini.google.com을 열고 설정의 **연결된 앱**에서 커스텀 앱을 추가해 연결 주소를 넣습니다. 추가한 뒤에는 휴대전화의 Gemini 앱에서도 쓸 수 있습니다. 개인 구글 계정이어야 하고, 구글이 나라와 계정에 따라 이 기능을 막아 둘 수 있습니다.

## 연결 끊기

- 내 연결: AI에게 "grader 연결을 지워 줘"라고 말합니다. 직접 하려면 Codex는 `codex mcp logout grader`, Claude Code는 `/mcp`의 `grader`에서 로그아웃합니다. Antigravity는 MCP 서버 목록에서 지웁니다.
- 모든 연결: 선생님 암호를 바꾸면 모두 끊깁니다.

## 관리하는 사람에게

주소가 바뀌면 `.mcp.json`(Codex, Claude Code)과 `mcp_config.json`(Antigravity)을 함께 고치고, `.claude-plugin/plugin.json`과 `.antigravity-plugin/plugin.json`의 버전을 올립니다. 일하는 순서는 `skills/grading/SKILL.md`에 있습니다.
