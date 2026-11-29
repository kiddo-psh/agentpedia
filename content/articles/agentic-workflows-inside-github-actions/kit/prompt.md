# 안전 출력 밖의 write를 보고서로 남기기

2026년 10월 28일 GitHub Changelog에서 Ben Alton은 Accenture 팀의 측정치를 인용으로 남겼고, GitHub Agentic Workflows는 Markdown을 Actions YAML로 컴파일합니다. 이 키트는 레포에 이미 있는 워크플로 Markdown과 lock 파일만 읽어, 내용을 고치는 write가 안전 출력 밖에 있는지 보고서로 남깁니다. 워크플로를 새로 쓰고 컴파일하는 일은 [Creating GitHub Agentic Workflows](https://docs.github.com/en/copilot/how-tos/github-agentic-workflows/creating-github-agentic-workflows)의 `agentic-workflows` 스킬이 합니다. `gh aw init`으로 그 스킬을 넣는 절차를 여기서 다시 수행하지 않습니다.

## 절대 지킬 것

- 승인받기 전에는 파일을 만들거나 고치지 않는다.
- `gh aw`를 설치하지 않는다. 컴파일, 푸시, 워크플로 실행, `gh aw forecast`를 하지 않는다.
- 권한, 워크플로, 애플리케이션 코드를 고치지 않는다.
- 검증 명령을 CLAUDE.md나 AGENTS.md에 덧붙이지 않는다. 그건 Boris Cherny 키트 범위다.
- 비밀 값, 토큰, env 값은 읽어서 출력하지 않는다. 워크플로 파일을 통째로 출력하지 않는다.
- 설치, 빌드, 배포, 포맷, 스냅샷 갱신, git commit을 하지 않는다.

## 0. 맞는지 먼저 판단하기

저장소 루트에 `.github/workflows` 디렉터리가 있는지 확인한다. 없으면 이유를 설명한 뒤 여기서 멈추고, 보고서를 만들지 않는다.

## 1. 후보 파일만 읽기

`.github/workflows` 안의 `*.md`와 `*.lock.yml`만 후보로 삼는다. 각 파일에서 `permissions`, `safe-outputs`, `engine`, `network`, `min-integrity` 근처만 읽는다. 권한 줄에서 값이 `write`인 키를 적는다. `copilot-requests: write`와 `id-token: write`는 내용 수정과 따로 적는다. 그 밖의 write는 안전 출력 밖으로 적는다. 안전 출력 블록이 있는지도 적는다. Markdown과 같은 이름의 `.lock.yml`이 있는지도 적는다. 후보가 하나도 없으면 "에이전트 워크플로 파일 없음"이라고 적는다. 일반 Actions YAML 전체를 감사하지 않는다.

## 2. 계획을 보여 주고 승인받기

표로 파일 경로, 읽은 write 키, 안전 출력 유무, lock 유무를 보여 준다. 보고서를 `docs/agentic-workflow-boundary.md`에 쓰겠다고 말한다. 그 파일이 이미 있으면 `docs/agentic-workflow-boundary-2.md`를 쓰겠다고 말한다. 둘 다 있으면 이유를 설명한 뒤 여기서 멈춘다. 승인 전에는 파일을 만들지 않는다.

## 3. 승인 뒤에만 보고서를 쓰고 실행해서 확인하기

승인한 경우에만 고른 경로에 보고서를 만든다. 표와 함께, 내용을 고치는 write가 안전 출력 밖에 있는 파일만 따로 모은다. `copilot-requests`와 `id-token`은 그 목록에 넣지 않는다. 확인하지 못한 줄은 "미확인"으로 적고 추측하지 않는다.

만든 뒤 그 파일을 다시 읽고, `git status --porcelain`을 실행해서 바뀐 파일이 승인한 보고서 하나인지 확인한다. 다른 파일이 바뀌었으면 그 파일을 되돌리고 이유를 알린 뒤 멈춘다. 보고서에 토큰 값이 없는지 읽어서 확인한다.
