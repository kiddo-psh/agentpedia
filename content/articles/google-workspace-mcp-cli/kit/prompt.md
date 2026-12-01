# 목표: Workspace 호출을 외부 REST와 공식 MCP로 나누기

2026년 11월 24일 공지와 2026년 12월 1일 쿼터 문서에서 외부 에이전트의 Workspace REST 직접 호출은 2027년 2월 1일부터 고른 티어와 상관없이 Standard 한도에 남는다. 더 높은 한도는 공식 MCP 또는 gwscli와 Scaled 쪽에 있다. 내부 전용은 REST를 남길 수 있다. GitHub의 gws는 공식 CLI가 아니다. 이 키트는 레포의 호출을 그 칸으로 나누는 목록만 만든다. 설치, 로그인, 토큰 측정은 하지 않는다. 전환 절차는 아래 문서에 맡긴다.

- https://developers.google.com/workspace/guides/configure-mcp-servers
- https://developers.google.com/workspace/guides/workspace-cli
- https://developers.google.com/workspace/guides/quota-usage-tiers

## 절대 지킬 것

- 승인받기 전에는 파일을 만들거나 고치지 않는다.
- Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat를 포함한 Workspace API를 호출하지 않는다. `gwscli`를 설치하거나 로그인하지 않는다. `gcloud`로 서비스를 켜지 않는다.
- 토큰, 지연, 요청 수, 비용을 추정하거나 표에 채우지 않는다. 재지 않았으면 칸은 없다.
- OAuth 클라이언트를 만들거나 `is_agentic`을 바꾸지 않는다. 비밀, 토큰, 클라이언트 시크릿의 값은 출력하지 않고 경로와 줄 번호만 적는다.
- 검증 명령을 CLAUDE.md나 AGENTS.md에 덧붙이지 않는다. 그건 Boris Cherny 키트 범위다.
- 애플리케이션 코드, 커밋, 푸시, 의존성 설치를 하지 않는다.

## 0. 맞는지 먼저 판단하기

레포를 읽는다. `gmail.googleapis.com`, `drive.googleapis.com`, `docs.googleapis.com`, `sheets.googleapis.com`, `slides.googleapis.com`, `chat.googleapis.com`, `calendar-json.googleapis.com`, `googleapis.com/gmail`, `googleapis.com/drive`, `googleapis.com/docs`, `googleapis.com/calendar`, `mcp.googleapis.com`, `people.googleapis.com`, `gwscli`, `gwscli`가 아닌 `gws` 중 하나가 없으면 이유를 설명한 뒤 여기서 멈춘다. 해당하지 않으면 `docs/workspace-agent-access.md`를 만들지 않는다.

## 1. 읽기만 하고 실제로 실행해서 분류하기

추측하지 말고 `rg`로 검색해 경로와 줄 번호를 모은다. 값이 비밀로 보이면 값은 적지 않는다.

- 공식 MCP: 호스트가 `gmailmcp`, `drivemcp`, `docsmcp`, `sheetsmcp`, `slidesmcp`, `calendarmcp`, `chatmcp`, `tasksmcp`로 끝나는 `googleapis.com`, 또는 `people.googleapis.com/mcp`.
- 공식 CLI: `gwscli`라는 명령이나 바이너리.
- 공식 CLI가 아닌 gws: `gwscli`에 포함되지 않은 `gws` 토큰. 공식 명령으로 세지 않는다. GitHub의 커뮤니티 도구인지는 저장소 주소가 보일 때만 적고, 아니면 미상으로 둔다.
- 외부 REST 후보: 위의 MCP 호스트가 아닌 Gmail·Drive·Docs·Sheets·Slides·Calendar·Chat의 REST 호스트나 경로. `people.googleapis.com`은 `/mcp`가 없으면 REST 후보로 둔다. 레포만으로 외부 에이전트인지 내부 전용인지 알 수 없으면 내부 여부는 미상이다. 문서에 같은 조직 전용이라고 적혀 있을 때만 내부 후보로 올린다.
- `is_agentic`이나 "AI-powered agent" 문자열이 보이면 파일 경로만 적는다. 값을 바꾸지 않는다.

검색 명령은 파일을 바꾸지 않는 `rg`만 쓴다. 네트워크 요청은 보내지 않는다.

## 2. 표 계획을 보여주고 승인받기

`docs/workspace-agent-access.md`에 넣을 표를 먼저 보여 준다. 칸은 경로, 분류, 한 줄 근거, 내부 여부(예/후보/미상)다. 다음 단계 칸에는 공식 문서 URL 세 개만 적는다. 승인 전에는 파일을 만들지 않는다. 같은 이름의 파일이 있으면 덮어쓰지 말고 다른 이름을 제안한 뒤 고를 때까지 멈춘다.

## 3. 승인 뒤에만 파일을 만들기

승인한 경우에만 그 파일을 만든다. 만든 뒤 `rg -n . docs/workspace-agent-access.md`를 실행해서 토큰 값이나 요청 수 숫자가 들어가지 않았는지 확인한다. 검색으로 찾은 경로가 표에 있는지만 맞춘다.
