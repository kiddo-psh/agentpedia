# 점검 체크리스트

## 판정

- [ ] `.github/workflows`가 없으면 보고서를 만들지 않고 이유를 알린 뒤 멈췄다.
- [ ] 후보를 `*.md`와 `*.lock.yml`로 한정했고, 일반 Actions YAML 전체를 감사하지 않았다.
- [ ] 각 후보에 잡 이름, 읽은 write 또는 write-all, 안전 출력 유무, 같은 이름의 lock 유무, 판정이 적혀 있다.
- [ ] `copilot-requests: write`와 `id-token: write`를 저장소 내용을 고치는 write와 나눠 적었다.
- [ ] `safe_outputs`, `conclusion`, 안전 출력 종류 잡의 write를 안전 출력 밖으로 적지 않았다.
- [ ] Markdown 최상위 permissions의 그 외 write와 `write-all`, lock의 `agent` 잡 write만 안전 출력 밖으로 적었다.
- [ ] 이름을 확인하지 못한 잡의 write는 "커스텀 또는 미확인"이고, 안전 출력 안이라고 단정하지 않았다.

## 변경

- [ ] 승인 전에는 파일을 만들지 않았다.
- [ ] 만든 파일이 `docs/agentic-workflow-boundary.md` 또는 `docs/agentic-workflow-boundary-2.md` 하나뿐이다.
- [ ] `gh aw` 설치, 컴파일, 푸시, 워크플로 실행을 하지 않았다.
- [ ] 권한, 워크플로, 애플리케이션 코드, CLAUDE.md, AGENTS.md를 고치지 않았다.
- [ ] `git status --porcelain`으로 승인하지 않은 변경이 없는지 확인했다.
- [ ] 비밀 값을 출력하거나 보고서에 적지 않았다.
