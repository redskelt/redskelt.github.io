---
title: "초보자를 위한 pstack — 단테의 완전정복 영상 정리 (pstack 0.15.51 원본 대조)"
date: 2026-12-21 18:45:33 +0900
categories: [AI]
tags: [pstack, ClaudeCode, 에이전트스킬, 하네스, 단테]
---

단테 채널이 12월 21일에 올린 25분 46초짜리 영상이다. 제목은 "초보자를 위한 피스택 완전정복하기"다. 출발점이 재미있다. **작은 버그 하나를 맡겼더니 pstack을 켠 쪽이 두 배 넘게 느렸다.** 그런데 React Compiler를 만드는 개발자는 왜 매일 이걸 쓸까? 그 질문에서 시작해 설치, 8단계 지도, 스킬 실행 화면, 초보자용 결정 나무까지 한 번에 훑는다.

영상의 설명은 이 기기에 설치된 pstack 원본(`cursor/plugins`의 [pstack](https://github.com/cursor/plugins/tree/main/pstack) 0.15.51, 영상 촬영 버전과 같다)의 README, 공식 가이드, Claude Code 어댑터 문서, 스킬 파일로 하나씩 확인했다(확인 시점 2026-12-21). 영상과 원문이 다른 곳은 따로 적었다. 설명란에 따르면 내레이션은 본인 목소리로 학습한 TTS이고, 점토 로봇 그림은 AI로 만들었다. 비용이 크거나 GitHub PR이 필요한 일부 스킬(arena · swarm · autopilot-full · reflect · automate-me · correct 등)은 직접 돌리지 않고 공식 가이드 기준으로 설명했다고 밝힌다. pstack 자체가 처음이라면 이 블로그의 [pstack 입문 가이드]({% post_url 2026/2026-10-26-pstack-guide %})를 먼저 봐도 좋다.

{% include video id="fxpMsIGovYI" provider="youtube" %}

## 한 줄 요약

pstack은 **느리지만 규율이 있다.** 작은 버그는 그냥 Claude Code가 두 배 넘게 빠르지만, 재현 · 실패 테스트 먼저 커밋 · 수정 전후 출력 · 보고서를 세 번 다 지킨 건 pstack 쪽이었다. 그래서 초보자가 기억할 건 세 가지다. **공식판을 깔고 검증 스킬을 만들고, 큰 일만 `/pstack:poteto-mode` 한 줄로 맡기고, 막히면 `/pstack:poteto-help`.**

## 비교 실험: 두 배 느린데 왜 쓰나

![같은 버그를 맡긴 두 화면. 왼쪽 일반 Claude Code는 24초 만에 고쳤지만 "커밋은 하지 않았습니다"로 끝나고, 오른쪽 pstack은 1분 1초가 걸렸고 원칙 6개 적용과 브랜치 fix/retry-duplicate-rows를 보고한다](/assets/img/posts/pstack-beginner-dante/side-by-side.png)

실험 대상은 주문 다섯 건을 CSV로 내보내는 55줄짜리 CLI다(1:12). 실패한 뒤 재시도하면 앞 세 행이 두 번 쓰이는 버그를 심어 두었다. 먼저 "재시도하면 행이 두 번 쓰여, 고쳐줘"만 넣은 일반 Claude Code는 24초 만에 임시 파일과 rename으로 고치고 테스트 세 개를 통과시켰지만, 마지막 줄이 "커밋은 하지 않았습니다"였다. 같은 저장소에 `/pstack:poteto-mode`를 붙이고 "재현 먼저, 수정 뒤 검증"만 덧붙이자 1분 1초가 걸렸고, 새 브랜치에 실패 테스트 커밋부터 쌓은 뒤 수정 커밋을 올렸다.

![-p 모드 각 2회 실측. pstack 없이 22.1초 · 24.3초, 0.18~0.20달러, 2.1k~2.5k 토큰. pstack 켜기 53.7초 · 53.6초, 0.39~0.40달러, 5.2k 토큰. 위에 "없이 쪽이 약 2.3배 빠름 · 비용 절반 이하"](/assets/img/posts/pstack-beginner-dante/bench.png)

우연일 수 있어 비대화형(`-p`) 모드로 각각 두 번씩 더 돌렸다. 화면에 나온 영상 제작자의 측정은 위 그림과 같다. 회귀 테스트는 양쪽 다 추가해 통과했다. 차이는 작업 규율표에서 났다. 없는 쪽은 두 번 중 한 번 사전 재현을 건너뛰었고 세 번 모두 main에 커밋하지 않은 요약만 남겼다. pstack은 세 번 모두 사전 재현, 실패 테스트 먼저 커밋, 수정 전후 출력, 원칙 보고를 지켰다.

영상은 한계도 둘 짚는다. 55줄짜리 작은 CLI 결과라 큰 저장소에서도 같은 비율이라고 단정할 수 없다. 그리고 공식 가이드도 작은 수정엔 쓰지 말라고 한다. 원문 `docs/guide/01-setup.md`의 토큰 아끼는 법 목록에 실제로 이 문장이 있다. "Save `/poteto-mode` for work that needs rigor. A small, obvious edit doesn't." 같은 곳에 pstack이 서브에이전트와 리뷰 패널에 토큰을 더 쓰는 게 "엄격함의 값"이라고 적혀 있다.

## pstack은 무엇이고, 초보자 함정 1위

pstack은 로렌 탄(Lauren Tan, GitHub 이름 poteto)이 만든 에이전트 작업 방식 플러그인이다(3:05). 원칙은 "빨리 가고 싶으면 먼저 깊게 가라"다. `plugin.json`의 설명 첫 문장도 "if you want to go fast, go deep first"다. 영상은 대충 만들어 내는 공장 대신 레시피와 검수 기준을 갖춘 주방 매뉴얼을 건네주는 셈이라고 비유한다.

| 영상의 설명 | 원본에서 확인한 것 |
|---|---|
| 스킬 60개: 진입점 poteto-mode 1개, 작업 스킬 35개, 원칙 24개 | `skills/` 폴더가 60개, 원칙(`principle-*`)이 24개. 나머지가 진입점 1개와 작업 스킬 35개다 |
| 상황별 레시피인 플레이북 22개 | `skills/poteto-mode/playbooks/`에 22개(bug-fix, feature, investigation, opening-a-pr, autonomous-run 등) |
| 원래 Cursor용이지만 Claude Code에도 깐다 | 가이드 01장에 Claude Code 설치법이 따로 있고, 도구 · 모델 · 경로 차이는 `docs/harness/claude-code.md` 어댑터 문서에 표로 정리돼 있다 |

![disable-model-invocation: true 자물쇠 그림. 스킬 60개를 나타내는 칸 중 59개가 잠겨 있다](/assets/img/posts/pstack-beginner-dante/manual-invocation.png)

영상이 꼽는 초보자 함정 1위는 **깔아만 두면 알아서 켜지지 않는다**는 점이다(4:37). 스킬 60개 중 59개에 자동 호출을 막는 설정(`disable-model-invocation: true`)이 걸려 있다. 원본에서 세어 봐도 59개이고, 빠진 하나는 `setup-pstack`이다. 그러니 중요한 일에는 사람이 `/pstack:poteto-mode`를 직접 붙여야 한다. 작업 중에 다른 스킬이 필요해지면 에이전트가 그 스킬 문서를 직접 읽어 따라간다. 어댑터 문서도 Claude Code에서 다른 pstack 스킬을 부를 때는 `Skill` 도구가 대부분 거부하니 `SKILL.md`를 읽고 따르라고 적어 둔다. 또 Claude Code에서는 명령 앞에 `pstack:`이 붙는다. 가이드는 Cursor 기준으로 `/poteto-mode`처럼 적혀 있다.

## 설치와 첫 세팅: 검증 스킬에는 꼭 yes

![Claude Code 공식 설치 두 줄. 1단계 /plugin marketplace add cursor/plugins, 2단계 /plugin install pstack@cursor-plugins. 아래에 나중에 업데이트할 때 claude plugin update pstack@cursor-plugins(서드파티 마켓 자동 갱신 OFF)](/assets/img/posts/pstack-beginner-dante/install.png)

예전에 커뮤니티 포트(0.9.36)를 깔았다면 스킬 구성과 훅이 다르니 먼저 지운다(5:48). 공식 설치는 두 줄이다.

```text
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
/pstack:setup-pstack
```

README에 따르면 Claude Code는 서드파티 마켓플레이스의 자동 업데이트를 꺼 두므로, 설치한 버전에 머문다. `/plugin`의 marketplaces 탭에서 `cursor-plugins`의 자동 업데이트를 켜거나, 한 번만 올릴 때는 `claude plugin update pstack@cursor-plugins`를 쓴다.

`/pstack:setup-pstack`은 쓸 수 있는 모델을 찾고, 추론 예산(large · medium · small)을 묻고, 역할별 모델표를 보여 준 뒤 `~/.claude/rules/pstack-models.md`에 저장한다. 이 파일은 새 세션부터 자동으로 읽힌다.

![setup-pstack 끝 질문. "이 프로젝트에는 verification skill이 없습니다. 프로젝트 전용 verification skill을 만들까요?" 선택지 1. 만들기(/pstack:create-verification-skill 실행), 2. 건너뛰기](/assets/img/posts/pstack-beginner-dante/setup-verify.png)

설정 맨 끝에 "이 프로젝트에는 검증 스킬이 없습니다. 만들까요?"가 뜬다. 영상은 초보자라면 꼭 만들기를 고르라고 한다. 원문 01장도 "Of everything in this guide, the verification skill pays off the most"라고 적는다. 스스로 확인할 수 있는 에이전트는 확인이 통과할 때까지 계속 가고, 그렇지 못한 에이전트는 결과를 매번 사람에게 넘긴다는 이유다. 영상에서 실제로 돌려 보니 2분 15초 동안 저장소를 훑어 검증 스킬, 헬퍼 스크립트, 기능 지도를 만들었고, 끝내기 전에 직접 돌려 숨겨 둔 중복 행 버그를 증거와 함께 잡아냈다. 이어서 나오는 형식 검증(formal verification) 스킬 제안은 동시성 · 재시도 · 상태 기계처럼 버그 비용이 큰 코드용이라 첫 설치에서는 건너뛰어도 된다고 한다. 원문도 그런 코드가 아니면 no라고 하고 나중에 돌리라고 한다.

## 8단계 지도와 배차실 한 줄 공식

영상(7:35)은 pstack 전체를 여덟 칸짜리 지도로 그린다. 설치는 한 번, 매번 **배차실**(`/pstack:poteto-mode`)에서 출발한다. 윗줄은 이해(읽기만) → 설계(모양 잡기), 아랫줄은 만들기 · 청소 → 검증 · 출하 → 밤샘 모드 → 내 것으로 만들기다. 원칙 24개가 모든 단계 밑에 깔려 있고, 막히면 `/pstack:poteto-help`를 부른다.

![배차실 공식 한 줄: 목표와 확인 방법을 내 말로 주라. ① 목표(무엇이 잘못됐나) ② 기준(통과 · 실패 조건) ③ 증거(보고 싶은 출력) ④ 단서(이미 아는 파일) ⑤ 제약(건드리지 말 곳)](/assets/img/posts/pstack-beginner-dante/prompt-formula.png)

목표 문장을 던지면 배차실이 22개 플레이북 중 맞는 걸 골라 단계마다 필요한 스킬을 부른다(8:35). "재시도하면 행이 두 번 쓰인다. 재현 먼저 하고 고쳐서 검증해 줘"라고 치면 Bug fix 플레이북을 골라 재현부터 PR 열기까지 여섯 단계가 잡힌다. 공식은 **목표와 확인 방법을 내 말로 주라**는 한 줄이다. 영상이 꼽은 나쁜 예는 둘이다. "더 좋게 만들어 줘"는 통과 기준이 없고, "/architect 다음 /arena 다음 /interrogate"처럼 스킬 이름을 나열하면 배차실의 레시피 순서가 오히려 꼬인다. 원인 추측은 아껴 두고, 같은 채팅에서 주제를 바꿀 때는 "new task"라고 말해 준다.

## 이해 · 설계 · 만들기 스킬 실행 화면

영상의 장점은 스킬마다 실제 터미널 출력과 걸린 시간을 보여 준다는 점이다.

![/pstack:how 실제 출력. 5. 남은 한계로 실패하면 .tmp가 남는다, tmp 이름 고정으로 동시 실행 시 섞인다, fsync를 하지 않는다, CSV escaping이 없다를 짚고 Churned for 1m 4s로 끝난다](/assets/img/posts/pstack-beginner-dante/how-output.png)

**이해 4종**(10:06)은 코드를 고치기 전에 읽고 묻는 스킬이다. 조사만 원할 때는 "아직 코드는 건드리지 마"를 붙인다.

| 스킬 | 영상의 비유 | 영상에서 돌린 결과 |
|---|---|---|
| `/pstack:how` | 기계 사용 설명서 | 읽기 전용 서브에이전트가 재시도와 파일 쓰기 흐름을 짚고, 남은 한계(임시 파일 잔존, fsync 없음, CSV 쉼표 처리 없음)까지 1분 4초 |
| `/pstack:why` | 회의록 · 일지를 뒤지는 탐정 | 커밋 세 개를 훑어 작성자 기록과 "제 추론(기록 밖)"을 갈라 답함, 19초 |
| `/pstack:teach` | 일대일 과외 | "나를 설득해 줘"로 돌려 Mermaid 흐름도로 중복 원인을 설명, 26초 |
| `/pstack:recall` | 어제 작업 수첩 | 새 채팅에서 지난 대화와 git 상태를 읽어 남은 할 일을 한 장으로, 28초 |

![설계 4종 비교 카드. /architect 경계 설계 먼저, /arena 병렬 경쟁 합치기, /swarm 구역 분할 점검, /interrogate diff 적대적 공격](/assets/img/posts/pstack-beginner-dante/design-four.png)

**설계 4종**(12:18)은 pstack에 따로 계획 스킬이 없는 대신 짧은 프로토타입과 함께 설계를 굳히는 도구다. `/pstack:architect`는 `--json` 플래그를 추가하는 과제에 코드는 한 줄도 안 건드리고 설계안 · 테스트 계획 · 기존 버그 경고를 34초 만에 냈다. `/pstack:interrogate`는 고친 브랜치의 diff를 공격하게 해 5분 45초 동안 리뷰어가 돌았고, 영상의 실행에서는 Opus 리뷰어가 0건, Fable 리뷰어가 재현 스크립트까지 만들어 3건을 보고했다. 아레나(같은 과제를 여러 워크트리에서 경쟁시켜 1등의 장점을 합침)와 스웜(구역을 나눠 동시에 점검하는 분업반)은 비용 때문에 직접 돌리지 않았다.

**만들기 · 청소**(14:26)는 셋이다. `/pstack:tdd`는 9줄짜리 실패 테스트를 먼저 확인하고 최소 수정으로 35초 만에 끝냈다. `/pstack:unslop`은 홍보성 단어와 긴 대시로 도배한 README를 고치다가 "재시도가 안전하다"는 README 문장이 거짓이라는 것까지 잡았다. `/pstack:no-comments`는 주석 13개를 지우면서 우회 코드를 표준 CSV 따옴표 처리로 바꿨다. 영상이 짚은 구분 하나는 원문과 일치한다. 플레이북에 나오는 코드 청소용 `/deslop`은 pstack이 아니라 `cursor-team-kit` 플러그인 소속이다. 가이드 05장은 없으면 "설명조 주석, 근거 없는 방어 코드, 죽은 호환 경로, 관계없는 수정을 지워 달라"고 말로 시키라고 한다.

## 가장 중요한 단계: 검증과 출하

pstack이 가장 싫어하는 말은 "컴파일됐어요"다(16:19). 빌드는 동작의 증거가 아니다. 요리사가 내기 전에 맛보듯 에이전트가 실제 앱이나 명령을 돌려 증거를 남기는 게 검증이다. 영상은 Matt Pocock 라이브 16분쯤 poteto가 "pstack을 안 쓰더라도 툴킷에서 가장 중요한 단 하나의 스킬은 검증"이라고 말한 대목을 인용한다. 21분쯤에는 앱을 띄우고 스냅샷을 찍는 반복 절차는 스크립트로 빼고 스킬에는 얇은 안내만 두라는 힌트가 나온다고 한다.

![demo13 Bug fix 실제 출력(49초). 수정 전 pass 1 · fail 2(중복 행 재현), 수정 후 같은 명령 재실행 pass 3 · fail 0, exported 5 rows to out/orders.csv(wc -l = 6행), 결정에 영향을 준 원칙 5개, deslop은 cursor-team-kit이 없어 건너뜀 · PR 미생성](/assets/img/posts/pstack-beginner-dante/bugfix-run.png)

Bug fix 플레이북 여섯 단계를 실제로 따라간 화면이 위 그림이다. 에이전트가 어댑터 문서와 플레이북을 읽고 곧장 재현부터 한다. 중복 행을 눈으로 확인한 뒤 실패하는 회귀 테스트 커밋을 먼저 쌓고, 그 위에 수정 커밋을 올린다. 수정이 끝나면 아까 실패했던 바로 그 명령을 다시 돌린다. 최종 보고서에는 결정에 영향을 준 원칙 다섯 개와, `/deslop`을 건너뛴 이유까지 적혀 있다. 이어서 로컬 bare 원격에 Opening a PR을 돌려 브랜치를 push하고 PR 본문을 쓰는 데 2분 48초가 걸렸다. Cursor 전용 기능(클라우드 검증자 등)은 Claude Code에서 한 줄 남기고 건너뛴다. 어댑터 문서의 규칙도 같다. `Skipped in Claude Code: <단계>. <이유>.` 한 줄을 남기고 멈추지 않고 다음 단계로 간다.

## 밤샘 모드는 검증 다음

순서를 거꾸로 잡으면 큰일 난다(19:07). 검증 못 하는 에이전트를 밤새 돌리면 엉망만 빨리 쌓인다. 밤새 맡길 때는 목표, 통과와 실패가 갈리는 완료 기준, 격리된 워크트리, 커밋 권한, 비상 정지 조건을 담은 짧은 지시서를 쓴다. "네 시간 동안 일해" 같은 시간 조건은 금물이다. 가이드 07장도 "a duration is not a finish condition"이라고 적는다. 또 밤샘 예시마다 나오는 `/loop`는 pstack 스킬이 아니다. 가이드는 Cursor의 내장 기능이라고 적고, 영상은 Claude Code에도 같은 이름이 있다고 덧붙인다.

아침에는 `/pstack:show-me-your-work`로 밤새 내린 결정을 감사한다. 다른 모델 계열의 리뷰어가 기록을 읽고, 답 끝에 사람이 봐야 할 Attention 항목만 뽑아 준다. 영상의 실행에서는 3분 55초 만에 push된 커밋 메시지가 동시 실행 상황에 부정확하다는 점과 폴더 삭제 시각까지 집어냈다. 라이브에서 화제가 된 autopilot-full은 직접 돌리지 않았고, poteto 본인도 51분쯤 "쉽게 된다고 팔고 싶지 않다"고 말했다며 초보자는 머지를 사람이 하는 autopilot-stack부터 익히라고 권한다.

## 원칙 다섯 개로 방향만 꺾기

원칙 24개는 외울 필요도, 직접 슬래시로 부를 일도 거의 없다(21:06). 에이전트가 엇나갈 때 이름 하나로 방향을 꺾는 용도다. 영상이 고른 다섯 개는 이렇다.

| 원칙 | 뜻 |
|---|---|
| Laziness Protocol | 최소 변경 |
| Prove It Works | 테스트 말고 실제 실행으로 증명 |
| Fix Root Causes | 임시 방어 코드 대신 근본 원인 수정 |
| Model the Domain | 흩어진 조건문 대신 타입과 상태 구조에 담기 |
| Guard the Context Window | 큰 출력은 서브에이전트에 맡겨 메인 컨텍스트 지키기 |

"Prove It Works 적용해서 테스트 말고 실제 CLI 출력을 가져와" 한 줄에 27초 만에 실제 중복 행 출력을 꺼내 왔다. 매번 길게 잔소리하는 것보다 원칙 이름 하나가 더 정확하게 먹힌다는 것이다.

## 내 것으로 만들기와 안내 데스크

poteto-mode는 결국 poteto 한 사람의 스타일이라, 마지막 단계는 내 프로젝트에 맞게 다듬는 것이다(22:22). 영상은 reflect(교훈을 분류해 사용자가 승인해야만 스킬을 고침), automate-me(최근 대화에서 습관을 뽑아 나만의 모드 스킬 초안을 만듦), correct를 소개만 하고 직접 돌리지는 않았다. correct의 철학은 라이브 31분쯤 poteto가 말한 "실수를 볼 때마다 린트 규칙으로 만들지 고민한다"는 대목과 이어진다. 고치는 우선순위는 아키텍처 → 타입 · 린트 · CI → 테스트 → 문서 순이다.

![poteto-help 실제 출력(12초). "which skill should I use to review this branch?"에 지금 main 브랜치이고 working tree가 깨끗해 diff가 비어 있다고 짚고, 복사 프롬프트 /pstack:interrogate the whole history from 15ca740과 /pstack:blast-radius 차이, 문서 링크를 준다](/assets/img/posts/pstack-beginner-dante/poteto-help.png)

막히면 `/pstack:poteto-help`를 부른다. README에도 "pstack이 처음이거나 어느 스킬 · 플레이북 · 원칙이 맞는지 모를 때"를 위한 스킬이고, 무엇을 하려는지 알아낸 뒤 그 부분에 답하고 입력할 프롬프트를 건넨다고 적혀 있다. 영상에서는 "이 브랜치 리뷰할 때 어떤 스킬을 쓰냐"는 질문에 12초 만에 interrogate를 추천하면서, 지금 main이라 diff가 비어 있다는 점까지 짚었다.

## 10초 결정 나무

![결정 나무 — 지금 뭘 칠까? ① 코드 먼저 알기(수정 금지) → /how · /why · /teach · /recall ② 작은 오타 · 한 줄 수정 → 그냥 Claude Code(pstack 미사용) ③ 큰 버그 · 새 기능 구현 → /pstack:poteto-mode · /architect · /tdd](/assets/img/posts/pstack-beginner-dante/decision-tree.png)

영상의 마무리(24:11)는 결정 나무와 초보자 3단계다.

1. 공식 최신판을 설치하고, `/pstack:setup-pstack` 끝에서 검증 스킬을 만든다.
2. 중요한 일은 `/pstack:poteto-mode` 한 줄에 목표와 확인 방법을 적는다.
3. 막히면 `/pstack:poteto-help`.

비용은 하나만 기억하면 된다. 이 실험에서 pstack은 시간과 토큰을 두 배 넘게 썼다. 작은 수정은 일반 Claude Code로 하고, 부담되면 `setup-pstack`을 다시 돌려 예산을 낮춘다. 원문 01장도 같은 방법(더 작은 예산이나 더 싼 모델, 패널 목록 줄이기)을 적어 둔다.

같은 pstack을 다룬 김플립 영상은 [pstack 입문 가이드]({% post_url 2026/2026-10-26-pstack-guide %})에, pstack과 반대편 끝(만들기 전에 질문하기)을 다룬 맷 포콕 스킬은 [맷 포콕 스킬 글]({% post_url 2026/2026-11-26-mattpocock-skills-grill-first %})에 정리해 두었다.
