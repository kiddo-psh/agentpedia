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

`.github/workflows` 안의 `*.md`와 `*.lock.yml`만 후보로 삼는다. 각 파일에서 `permissions`, `safe-outputs`, `engine`, `network`, `min-integrity`와 잡 이름 근처만 읽는다. 파일을 통째로 출력하지 않는다.

Markdown에서는 최상위 `permissions`만 본다. `safe-outputs` 블록은 선언된 안전 출력으로 적고, 그 안의 키를 write 권한으로 세지 않는다. 값이 `write`인 키를 적는다. `copilot-requests: write`와 `id-token: write`는 내용 수정과 따로 적는다. 그 외 최상위 write는 작성자가 직접 연 권한으로, 안전 출력 밖으로 적는다. `permissions:` 값이 `write-all`이면 GitHub Actions 문법의 모든 범위 쓰기로 적고 안전 출력 밖으로 둔다. gh-aw 권한 문서의 줄임말은 `read-all`, `{}`, `none`이다. `write-all`을 gh-aw가 컴파일하는지는 확인하지 못했으면 "미확인"으로 적는다.

lock에서는 잡 이름 아래의 `permissions`만 본다. 이름 목록은 [Compilation Process](https://github.github.com/gh-aw/reference/compilation-process/)의 전형적 lock 그림을 따른다. `write-all`은 [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)의 permissions 문법이다. 연 문서와 다르면 문서 쪽을 적고 아래 목록은 버린다. `agent` 잡의 write 또는 `write-all`은 안전 출력 밖이다. `detection` 잡의 write도 밖으로 적는다. `safe_outputs`, `conclusion`, `create_issue`, `create_discussion`, `add_comment`, `create_pull_request`, `create_pr_review_comment`, `create_code_scanning_alert`, `add_labels`, `assign_milestone`, `update_issue`, `update_release`, `push_to_pr_branch`, `upload_assets`, `update_project`, `report_missing_tool`, `noop`의 write는 안전 출력을 실행하는 권한으로 적고, 밖으로 적지 않는다. 그 외 잡의 write는 "커스텀 또는 미확인"으로 적고 안전 출력 안이라고 단정하지 않는다.

같은 이름 Markdown과 `.lock.yml`이 있는지도 적는다. 후보가 하나도 없으면 "에이전트 워크플로 파일 없음"이라고 적는다. 일반 Actions YAML 전체를 감사하지 않는다.

## 2. 계획을 보여 주고 승인받기

표로 파일 경로, 잡 이름, 읽은 write 또는 write-all, 안전 출력 유무, lock 유무, 판정(안전 출력 실행, 안전 출력 밖, 내용 수정 아님, 커스텀 또는 미확인)을 보여 준다. 보고서를 `docs/agentic-workflow-boundary.md`에 쓰겠다고 말한다. 그 파일이 이미 있으면 `docs/agentic-workflow-boundary-2.md`를 쓰겠다고 말한다. 둘 다 있으면 이유를 설명한 뒤 여기서 멈춘다. 승인 전에는 파일을 만들지 않는다.

## 3. 승인 뒤에만 보고서를 쓰고 실행해서 확인하기

승인한 경우에만 고른 경로에 보고서를 만든다. 표와 함께, 안전 출력 밖이거나 커스텀 또는 미확인인 항목만 따로 모은다. `copilot-requests`, `id-token`, `safe_outputs`와 `conclusion`과 안전 출력 종류 잡의 write는 그 목록에 넣지 않는다. 확인하지 못한 줄은 "미확인"으로 적고 추측하지 않는다.

만든 뒤 그 파일을 다시 읽고, `git status --porcelain`을 실행해서 바뀐 파일이 승인한 보고서 하나인지 확인한다. 다른 파일이 바뀌었으면 그 파일을 되돌리고 이유를 알린 뒤 멈춘다. 보고서에 토큰 값이 없는지 읽어서 확인한다.
