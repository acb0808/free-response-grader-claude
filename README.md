# 서술형 채점 Claude 플러그인

Claude에게 말해서 채점 앱의 문제 등록, 채점 관리, 학생 통계를 처리합니다. 이 저장소에는 연결 주소와 사용 안내만 있고 암호는 없습니다.

- 채점 앱: https://free-response-grader-demo.vercel.app
- 연결 주소(MCP): `https://free-response-grader-demo.vercel.app/api/mcp`

## 어떤 암호로 로그인하나

| 로그인할 때 넣는 것 | 할 수 있는 일 | 누구에게 |
|---|---|---|
| 앱 암호 | 모든 일. 학생 이름, 답안, 성적까지 | 본인과 학생 자료를 함께 보는 선생님 |
| 동료용 키(`MCP_KEY`) | 문제 등록과 오늘 할당만 | 문제만 함께 만드는 선생님 |

앱 암호로 연결하면 학생 이름과 성적이 내 Claude 대화로 전달됩니다.

## Claude Code에 설치하기

1. 터미널에서 두 줄을 실행합니다.

   ```
   claude plugin marketplace add acb0808/free-response-grader-claude
   claude plugin install grader@free-response-grader
   ```

2. Claude Code를 새로 열고 `/mcp`를 입력합니다.
3. `grader`를 골라 로그인합니다. 브라우저가 열리면 이름과 암호를 넣습니다.
4. "오늘 할당 보여 줘"라고 말해 확인합니다.

### 플러그인 없이 연결하기

```
claude mcp add --transport http --scope user grader https://free-response-grader-demo.vercel.app/api/mcp
```

그다음 Claude Code에서 `/mcp`로 로그인합니다. 도구는 모두 같고, 일하는 순서를 적은 안내만 빠집니다. 플러그인과 함께 쓰지는 마세요. 이미 이렇게 연결했다면 `claude mcp remove --scope user grader`로 지운 뒤 플러그인을 설치합니다.

## claude.ai나 Claude 앱에 연결하기

1. claude.ai 설정의 **커넥터**에서 커스텀 커넥터를 추가합니다.
2. 주소에 `https://free-response-grader-demo.vercel.app/api/mcp`를 넣습니다.
3. **연결**을 누르고 이름과 암호를 넣습니다.

Team이나 Enterprise 요금제에서는 조직 소유자가 먼저 커넥터를 추가해야 할 수 있습니다.

## 다른 선생님에게 전하기

위의 연결 주소와, 권한에 맞는 암호 하나를 따로 전하면 됩니다. 이 저장소는 누구나 볼 수 있으니 암호, 학생 자료, 문제 파일을 올리지 마세요. 암호는 단체 대화방에도 적지 마세요.

## 이렇게 말하면 됩니다

- "이 PDF의 문제 5개를 '12월 30일 고2' 폴더에 등록해 줘. 해설과 채점 기준은 이 파일이야."
- "고2A반에 등차수열 1단계 1~10번을 할당하고 지난 할당은 내려 줘."
- "확인할 답안 정리해 줘."
- "김민준 5번 답안 사진 보고 점수가 맞는지 봐 줘."
- "이번 주 반별 득점률하고 가장 많이 깎인 항목 알려 줘."

## 연결을 끊으려면

- 내 연결: Claude Code에서 `/mcp`의 `grader`를 골라 로그아웃합니다.
- 모든 연결: 앱 암호나 `MCP_KEY`를 바꾸면 그것으로 로그인한 연결이 모두 끊깁니다.

## 주소가 바뀌면

`plugins/grader/.mcp.json`의 주소를 고치고 `plugins/grader/.claude-plugin/plugin.json`의 버전을 올립니다. 선생님들은 `claude plugin marketplace update free-response-grader`와 `claude plugin update grader@free-response-grader`를 실행합니다.
