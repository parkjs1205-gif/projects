# 신규 프로젝트 공통 템플릿

토큰을 적게 쓰면서 Claude Code로 프로젝트를 시작하기 위한 틀입니다. `template` 폴더의 내용을 새 프로젝트 폴더에 복사해서 씁니다.

## 시작하기 (Windows PowerShell)

이 저장소 폴더에서 실행합니다. `$new`만 새 프로젝트 경로로 바꾸세요. 폴더 이름은 영문 소문자와 하이픈으로 짓습니다. 새 폴더에만 사용하세요. 같은 이름의 파일이 있으면 덮어씁니다.

```powershell
$new = "E:\Claude\Projects\new-project"
New-Item -ItemType Directory -Force $new | Out-Null
Copy-Item -Path .\template\* -Destination $new -Recurse -Force
```

그다음 새 프로젝트 폴더에서 Claude Code를 열고 `/start-project`를 입력합니다. 몇 가지 질문에 답하면 `CLAUDE.md`와 `docs/spec.md`의 빈칸이 채워집니다.

## 구성

| 파일 | 역할 | 읽히는 시점 |
|---|---|---|
| `CLAUDE.md` | 프로젝트 요약과 작업 방식 (공통 규칙은 상위 폴더의 `CLAUDE.md`) | 매번 |
| `.claude/settings.json` | 명령 출력 길이 제한, 읽지 않을 파일 | 설정으로만 적용 |
| `.claude/rules/firmware.md` | C/C++ 펌웨어 규칙 | C/C++ 파일을 다룰 때 |
| `.claude/skills/start-project/` | 새 프로젝트 시작 절차 | `/start-project`를 입력할 때 |
| `docs/status.md` | 진행 상황 | 필요할 때 |
| `docs/spec.md` | 목표, 범위, 사양 | 필요할 때 |
| `docs/decisions.md` | 결정 기록 | 필요할 때 |

## 토큰을 아끼는 사용 습관

1. 작업이 바뀌면 `/clear`로 대화를 새로 시작합니다. 이어서 할 내용은 먼저 `docs/`에 적어 둡니다.
2. 요청에 대상 파일, 범위, 완료 기준을 적습니다.
3. 큰 작업은 계획을 먼저 승인하고 시작합니다.
4. 긴 로그는 파일로 저장하고, 오류가 난 시각이나 찾을 문자열을 알려 줍니다.
5. 단순한 작업은 `/model`로 Sonnet을 고르거나 `/effort`를 낮춥니다.
6. 가끔 `/context`로 무엇이 자리를 차지하는지, `/usage`로 어디에 많이 썼는지 확인합니다.

## 내용을 추가할 때

- 그 프로젝트의 모든 작업에 필요한 내용만 `CLAUDE.md`에 적습니다. 상위 폴더의 `CLAUDE.md`도 함께 읽히므로 같은 내용을 반복하지 않습니다.
- 진행 상황과 시험 기록은 `CLAUDE.md`가 아니라 `docs/status.md`에 적습니다.
- 특정 파일에만 필요한 규칙은 `.claude/rules/`에 `paths` 조건을 붙여 넣습니다. 조건이 없으면 매번 읽힙니다.
- 가끔 쓰는 절차는 `.claude/skills/`에 스킬로 만듭니다.
