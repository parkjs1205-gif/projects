---
name: start-project
description: 새 프로젝트의 CLAUDE.md와 docs/spec.md 빈칸을 채운다.
disable-model-invocation: true
---

# 새 프로젝트 시작

1. `CLAUDE.md`와 `docs/spec.md`를 읽고, 폴더에 이미 있는 자료는 파일 이름만 훑어본다.
2. 자료에서 알 수 없는 것만 한 번에 묻는다.
   - 만들 것과 사용할 사람
   - 완료 기준
   - 하드웨어와 개발 환경 (MCU, 리더 칩, 언어, 빌드 도구)
   - 이번에 하지 않을 것
3. 답을 받아 두 파일의 괄호 빈칸을 채운다. 아직 정해지지 않은 항목은 "미정"으로 적는다. 짐작해서 채우지 않는다.
4. C/C++ 펌웨어가 없는 프로젝트라면 `.claude/rules/firmware.md`를 지워도 되는지 묻는다.
5. 2~4단계 작업 계획을 제안하고 승인을 기다린다. 승인 전에는 코드를 작성하지 않는다.
