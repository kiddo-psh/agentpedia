# 목표: 반복 업무 하나를 대시보드 프롬프트와 Agent SDK 중 어디로 둘지 보고서로 남기기

2026년 10월 Rustam Lalkaka는 Cursor Agent SDK에서 반복 업무 에이전트를 Markdown 지침, TypeScript 도구, 연결, 평가가 있는 코드 프로젝트로 둔다고 소개했다. 기사 claim은 그 반복 업무 하나를 대시보드 프롬프트(Cursor Automations), 앱 설정(Grok Bot), 버전 관리되는 Agent SDK 중 어디로 둘지 고르는 일이다.
프로젝트 골격과 배포는 공식 create-agent 스킬이 한다. 이 키트는 그 스킬을 실행하지 않고, 레포에서 고른 업무 하나만 `docs/agent-sdk-candidate.md`에 남긴다.

문서: https://cursor.com/docs/agent-sdk
스킬 경로(문서에 적힌 위치): `$(npm root -g)/@grok/agent-sdk/skills/create-agent/SKILL.md`
레이아웃: https://cursor.com/docs/agent-sdk/reference/project-layout
CLI replay: https://cursor.com/docs/agent-sdk/reference/cli
평가: https://cursor.com/docs/agent-sdk/evals

## 절대 지킬 것

- `npm install`, `agent-sdk init`, `agent-sdk dev`, `agent-sdk deploy`, replay로 웹훅 전송, 푸시를 하지 않는다.
- `bot/`와 `evals/`를 만들지 않는다. create-agent 스킬 절차를 이 키트 안에 다시 쓰지 않는다.
- 검증 명령을 CLAUDE.md나 AGENTS.md에 덧붙이지 않는다. 그것은 Boris Cherny 키트 범위다.
- 애플리케이션 코드, 의존성, 홈 전역 설정은 바꾸지 않는다.
- 키·토큰·비밀 값을 출력하지 않는다. 보이면 이름만 적고 `***`로 가린다.
- 설정 레퍼런스 장문을 베끼지 않는다. 파일 역할은 아래 확인분과, 열어 본 문서가 다르면 문서 쪽만 적는다.

## 0. 맞는지 먼저 판단하기

아래를 읽고 확인한다. 해당하지 않으면 **아무것도 바꾸지 말고 이유를 알린 뒤 멈춘다.**

- 현재 디렉터리가 사용자 레포다.
- PR 리뷰, 사고 조사, 규정 준수, 비슷한 반복 절차가 파일에 적혀 있다. 추측으로 절차를 만들지 않는다. 없으면 멈춘다.
- `docs/agent-sdk-candidate.md`가 이미 있으면 덮어쓰지 말고 이름을 묻는다.

시작 전 `git status --porcelain`과 `git rev-parse HEAD`를 기록한다.

## 1. 반복 업무 하나만 고르기 (읽기 전용)

레포를 읽고 반복 절차 후보를 경로와 함께 모은다. 본문이 없는 파일명은 후보가 아니다.

- 후보마다 경로, 하는 일 한 줄, 이벤트가 있다면 그 종류(PR, 사고, 일정, 없음)
- 이미 `bot/` 또는 `evals/`가 있으면 그것도 적는다. 있어도 새 프로젝트를 만들지 않는다.

후보가 여럿이면 사용자에게 하나를 고르게 한다. 고르기 전에는 파일을 쓰지 않는다.

## 2. 자리를 나누기

2026년 11월 29일(KST) 개요 문서의 축으로 고른 업무 하나만 분류한다. 페이지를 열 수 있으면 다시 읽고, 표가 다르면 연 문서의 말을 따른다.

- **Cursor Automations**: 대시보드의 프롬프트·모델·트리거로 충분하고, 일정이나 이벤트에 맞으며, 코드로 리뷰할 판단이 없다.
- **Grok Bot**: 앱에서 지침·스킬·연결 도구를 정하고, 코드를 쓰지 않고 대화로 충분한 일.
- **Agent SDK**: 지침·도구·연결·평가를 버전 관리하고 리뷰하고 테스트하고 다시 다듬을 일.

Agent SDK를 고른 경우에만, 만들 파일의 역할을 이름만 적는다. 2026년 11월 29일(KST) 레이아웃 문서의 역할은 다음과 같다. 연 문서와 다르면 문서 쪽을 적고 이 목록은 버린다.

- `bot/instructions.md`: 루트 에이전트의 상시 지침
- `bot/tools/`의 TypeScript 한 파일: 도구 하나
- `bot/mcp-connections/`의 TypeScript: 외부 MCP 연결이 있을 때만
- `evals/evals.config.ts`와 `evals/` 아래 `.eval.ts` 하나: 평가

replay 명령은 실행하지 말고 이름만 고른다. PR이면 `agent-sdk github replay`, GitLab이면 `gitlab replay`, Bitbucket이면 `bitbucket replay`, 사고면 `pagerduty replay`. 이벤트가 없으면 "없음"이라고 적는다.

`npm root -g`를 실행해 create-agent 스킬 파일이 있는지 확인한다. 없으면 설치하지 말고 문서 URL만 적는다.

## 3. 계획을 보여주고 승인받기

다음을 보여 주고 **승인 후에만** 파일을 쓴다.

- 고른 업무, 분류, 이유
- 보고서 경로 `docs/agent-sdk-candidate.md` (이미 있으면 합의한 다른 이름)
- Agent SDK인 경우 파일 역할과 replay 명령 이름. 파일을 만들지는 않는다.
- 사용자가 지정한 기존 런북에 보고서 경로 한 줄을 덧붙일지. 지정하지 않으면 덧붙이지 않는다.
- create-agent 스킬을 이 키트가 실행하지 않는다는 점

## 4. 승인된 범위만 적용하기

- 보고서만 새로 만든다. 날짜, 업무, 분류와 이유, 파일 역할(해당 시), replay 명령 이름, 스킬 경로 또는 문서 URL, 하지 않은 일을 적는다.
- 런북 한 줄을 승인했으면 그 파일에 보고서 경로만 덧붙인다. 절차 본문은 고치지 않는다.

## 5. 실행해서 확인하기

- `git status --porcelain`과 `git diff`를 실행해 승인 목록과 일치하는지 본다.
- `bot/`와 `evals/`가 이 키트 때문에 새로 생기지 않았는지 실행해 확인한다.
- 보고서에 스킬 URL 또는 경로, 고른 분류, 비밀 값 부재를 확인한다.
- `checklist.md`를 항목별로 보고한다.
