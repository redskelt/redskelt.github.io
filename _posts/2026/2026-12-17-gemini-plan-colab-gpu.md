---
title: "Gemini 요금제에 딸린 Colab GPU 쓰는 법 — Colab MCP로 채팅에서 GPU 작업 맡기기 (Mark Kashef 영상 두 편)"
date: 2026-12-17 19:10:00 +0900
categories: [AI]
tags: [GoogleColab, Gemini, MCP, 클라우드GPU, Blender, Higgsfield, MarkKashef]
---

Mark Kashef 채널이 12월 4일과 8일에 연달아 올린 영상 두 편을 묶어 정리했다. 주제는 하나다. **Gemini 유료 요금제에 Google Colab 컴퓨트 유닛(클라우드 GPU 사용량)이 딸려 오는데, 이걸 MCP로 AI 앱에 연결하면 채팅으로 무거운 GPU 작업을 맡길 수 있다**는 것이다. 1편은 기본 설정과 사례 3개를, 2편은 사례 6개를 더 보여 준다.

영상 내용은 자동 생성 자막과 설명란, 화면 프레임으로 확인했다. 요금제 혜택은 Google 공식 발표와 Colab 요금 페이지로, MCP 서버는 공식 저장소 README로 대조했다(확인 시점 2026-12-17). 영상과 원문이 다르거나 원문으로 확인되지 않는 곳은 본문에 따로 적었다.

> 1편 — This Is the BEST Feature in Your Gemini Plan (14:31, 2026-12-04)

{% include video id="nOk4XbwZvwE" provider="youtube" %}

> 2편 — You're Only Using 10% of Your Gemini Plan (15:41, 2026-12-08)

{% include video id="p8z7mUx4uck" provider="youtube" %}

## 한 줄 요약

로컬 AI 앱(Claude, Codex, Antigravity, T3 Code 등)에 **Colab MCP**를 붙이고, 프롬프트 끝에 *"Run this on my Google Colab GPU when resources are available"* 한 줄을 넣는다. 그러면 업스케일, 전사, 음성 복제, Blender 렌더 같은 GPU 작업이 내 노트북이 아니라 구글 서버에서 돌고, 요금제에 포함된 유닛에서 차감된다.

## Colab 컴퓨트 유닛이 뭔가

Colab은 영상의 비유대로 "코드용 Google Docs"다. 노트북(ipynb)을 브라우저에서 열지만 실제 실행은 구글 서버에서 한다. GPU를 쓰면 시간당 **컴퓨트 유닛**이 차감되고, 유닛은 Colab 유료 요금제나 종량제로 산다.

![Google Developers Blog 글 화면. 제목 Colab is now part of your Google AI plan, 날짜 SEPT. 22, 2026, 아래에 Colab 요금 선택 화면에 Google AI Plans 카드가 RECOMMENDED로 붙은 이미지](/assets/img/posts/gemini-plan-colab-gpu/google-blog.png)

Google은 2026년 9월 22일 [Colab is now part of your Google AI plan](https://developers.googleblog.com/colab-is-now-part-of-your-google-ai-plan/)에서 이 혜택을 발표했다. 발표와 [Colab FAQ](https://research.google.com/colaboratory/faq.html)로 확인한 내용은 다음과 같다.

- Google AI 유료 요금제 구독자는 Colab 유료 혜택(월별 컴퓨트 유닛, 더 빠른 가속기 우선 접근)을 받는다. 상세 혜택은 요금제마다 다르다.
- **Ultra**는 여기에 **중단 없는 백그라운드 실행**과 **Premium GPU**가 더해진다. 브라우저 탭을 닫아도 작업이 계속 돈다.
- 이미 Colab Pro나 Pro+를 쓰고 있다면 유닛이 같은 잔액에 합쳐진다.
- Google One 무료 체험 기간과 저장 공간 전용 요금제에는 포함되지 않는다. 지원 국가 순서대로 몇 주에 걸쳐 배포됐다.

비교를 위해 [Colab 요금 페이지](https://colab.research.google.com/signup)의 단독 요금제를 적어 둔다. 종량제는 100유닛에 $9.99, Pro는 월 $9.99에 100유닛, Pro+는 월 $49.99에 600유닛이다. 유닛은 90일 뒤 소멸한다.

### 요금제별 유닛 양은 공식 자료로 확인하지 못했다

영상은 이렇게 말한다.

- $20 요금제면 기본 GPU를 약 160시간 쓸 수 있다(1편 01:32).
- 작성자의 $100 Ultra 요금제는 약 $150어치, 1,500유닛이다(1편 03:05).
- 계산해 보면 유닛 가치가 요금제 가격과 거의 같다.

하지만 위 공식 발표와 FAQ에는 **요금제별 유닛 수가 나오지 않는다**. 제3자 글들은 AI Pro 200유닛을 공통으로 들지만, Ultra는 1,000·2,000 등으로 서로 다르게 적는다. 작성자도 구글이 수요에 따라 단가를 계속 바꾼다고 말한다. 숫자를 믿고 계획을 세우기 전에 내 계정의 잔량부터 확인하는 게 맞다. 아래 설정 4단계의 프롬프트로 바로 볼 수 있다.

**한도는 고정이다.** 유닛이 바닥나면 다음 주기까지 멈출 뿐, API처럼 카드에 추가 청구되지 않는다(1편 01:32). 영상이 이 혜택을 "부담 없는 GPU"로 부르는 이유다.

## 준비물 3가지

1편 00:43과 2편 04:53이 똑같이 세 가지를 든다.

1. 유료 Google AI 요금제(Pro 또는 Ultra)
2. 데스크톱 AI 앱: Antigravity, Claude, Codex 등. 2편은 여러 회사 모델을 한 채팅에서 바꿔 쓰는 T3 Code로 시연한다.
3. Google Colab MCP

![영상 2편 01:00 화면. 왼쪽 Gemini 카드에서 FREE 표시가 붙은 Colab MCP를 거쳐 오른쪽 Colab runtime 카드로 이어지고, 카드에는 Connected, GPU T4, RAM 15 GB가 적혀 있다](/assets/img/posts/gemini-plan-colab-gpu/colab-mcp-diagram.png)

MCP는 AI 앱과 외부 서비스를 잇는 커넥터다. 여기서는 AI 앱이 Colab 런타임을 빌려 코드를 실행하게 해 주는 다리 역할을 한다.

## 설정 순서

### 1. Colab MCP 설치

영상은 MCP 저장소 URL을 AI 앱 채팅에 붙여 넣고 **"install this for me"** 라고만 하면 된다고 말한다(1편 02:35, 2편 00:31). 저장소 주소는 화면과 설명란 키트에만 있고 자막에는 나오지 않는다.

![googlecolab/colab-mcp 저장소 README. 제목 Colab-mcp 아래 An MCP server for bridging your local agent to a Colab session in the browser 설명, Supported Clients로 Gemini CLI, Claude Code, Windsurf, Setup 아래 uvx로 git+https://github.com/googlecolab/colab-mcp 를 실행하는 mcpServers 설정](/assets/img/posts/gemini-plan-colab-gpu/colab-mcp-repo.png)

공식 저장소는 [googlecolab/colab-mcp](https://github.com/googlecolab/colab-mcp)다(Apache-2.0). README 기준으로 정리하면 이렇다.

- **하는 일**: 로컬 에이전트와 **브라우저에 열린 Colab 세션**을 잇는다.
- **클라이언트 조건**: `notifications/tools/list_changed`를 지원하고 내 기기에서 실행돼야 한다. 예로 Gemini CLI, Claude Code, Windsurf를 든다.
- **설치**: `uv`를 깔고 MCP 설정에 아래 항목을 넣는다.

```json
"mcpServers": {
  "colab-mcp": {
    "command": "uvx",
    "args": ["git+https://github.com/googlecolab/colab-mcp"],
    "timeout": 30000
  }
}
```

1편 설명란은 "headless MCP setup"이라고 적는데, 공식 README는 브라우저 세션 연결을 말한다. 작성자가 이 공식 서버를 그대로 썼는지, 런타임을 직접 켜고 끄는 다른 MCP(비공식 구현이 여럿 있다)를 썼는지는 영상만으로는 알 수 없었다. 따라 할 때는 쓰려는 MCP의 README에서 런타임 생성·종료를 지원하는지 먼저 본다.

### colab-mcp와 google-colab-cli는 다르다

Google은 Colab용 공식 도구를 하나 더 내놨다. 터미널에서 런타임을 다루는 [googlecolab/google-colab-cli](https://github.com/googlecolab/google-colab-cli)다. 두 도구를 헷갈리기 쉬워서 colab-mcp 소스(마지막 커밋 2026-04-01, `b9ab389`)와 CLI README를 보고 차이를 정리했다.

colab-mcp는 **중계기**다. 동작 순서는 이렇다.

1. 내 컴퓨터에 토큰이 걸린 WebSocket 서버를 연다.
2. 처음에 AI가 쓸 수 있는 도구는 "Colab 브라우저 연결 열기" 하나뿐이다. 이 도구를 부르면 브라우저에 Colab 스크래치 노트북이 열린다.
3. 그 페이지가 로컬 서버에 다시 접속하면 노트북 편집·실행 도구가 열린다. 실제 도구는 Colab 웹 화면이 제공한다.

서버 코드에는 GPU 선택, 런타임 종료, 잔량 조회 기능이 없다.

| | colab-mcp | google-colab-cli |
|---|---|---|
| 형태 | MCP 서버(중계기) | 명령줄 도구 `colab` |
| 브라우저 | Colab 탭이 열려 있어야 함 | 필요 없음(처음 로그인할 때만) |
| GPU 선택 | Colab 화면에서 사람이 고름 | `colab new --gpu T4` 처럼 지정(L4, A100, H100 등) |
| 자동 종료 | 없음 | `colab run`(켜고, 실행하고, 끄기), `colab stop` |
| 잔량 조회 | 없음 | `colab usage` |
| 파일 전송 | 노트북 안에서 처리 | `colab upload`, `colab download` |
| 잘 맞는 상황 | 노트북을 보면서 AI와 같이 편집할 때 | 작업을 통째로 맡기고 결과만 받을 때 |

영상처럼 "GPU가 켜지고, 일하고, 꺼지고, 비용을 보고하는" 흐름은 CLI 쪽 기능에 가깝다. 직접 구성한다면 CLI를 기본으로 쓰고, 노트북을 같이 고치는 대화형 작업이 필요할 때 colab-mcp를 함께 붙이면 된다. CLI README에 따르면 Antigravity 플러그인이 두 도구를 함께 묶어 제공한다.

### 2. 구글 계정 로그인

설치 중에 구글 로그인을 요구한다. Ultra 혜택을 쓰려면 Ultra 계정으로 로그인한다. 한 번만 하면 된다(1편 02:35).

### 3. 쓸 수 있는 GPU 확인 (선택)

![영상 1편 02:38 화면. Colab 노트북 위에 Change runtime type 대화상자가 열려 있고, Hardware accelerator 항목에 CPU, H100 GPU, G4 GPU, A100 GPU, L4 GPU, T4 GPU, v6e-1 TPU 같은 선택지가 보인다](/assets/img/posts/gemini-plan-colab-gpu/runtime-type.png)

Colab에서 **Runtime → Change runtime type**을 열면 요금제에 따라 고를 수 있는 GPU·TPU가 보인다(1편 02:00). 화면은 작성자의 Ultra 계정이다. MCP로 쓸 때는 이 화면을 직접 만질 필요가 없고, 프롬프트에 원하는 GPU 사양을 적으면 된다.

### 4. 잔량 확인과 시험 부팅

![영상 1편 03:20 화면. T3 Code 채팅에 Colab GPU 잔량을 달러로 확인하고 스타터 GPU를 켰다가 끄라는 요청이 있고, 답변에 starter T4 GPU를 3.10초 만에 켜고 Colab 대시보드를 연 뒤 바로 껐다는 내용과 Summary 표가 보인다](/assets/img/posts/gemini-plan-colab-gpu/budget.png)

연결이 끝나면 요청에 "Google Colab"만 언급해도 AI가 MCP를 쓴다. 영상의 첫 요청은 잔량 확인과 시험 부팅이었다.

> Check how much Google Colab GPU time I have left in dollars, spin up a starter cloud GPU, open the live Google Colab dashboard so I can see the GPU meter turn green, and then shut the cloud computer right back down. Show me a short summary table with my balance and how many seconds it took to boot.

T4 GPU가 3.10초 만에 켜졌다. 작성자는 작업이 끝나면 런타임이 저절로 꺼진다는 점을 강조한다(1편 03:35). 다만 2편 02:33에서는 "안 꺼졌으면 직접 확인하라"고 덧붙인다. 그래서 프롬프트에 "끝나면 GPU를 꺼 줘"를 넣어 두는 편이 안전하다.

## 프롬프트 공통 틀

9개 사례의 프롬프트는 모두 같은 다섯 칸으로 이뤄져 있다.

```text
[입력]  내 ○○ 폴더의 파일을 가져와서
[작업]  ~~해 줘 (품질 조건을 구체적으로)
[실행]  Run this on my Google Colab GPU when resources are available.
[출력]  결과는 △△ 폴더에 저장하고
[보고]  걸린 시간과 비용을 센트 단위 표로 보여 줘.
```

마지막 칸이 중요하다. 매번 비용을 보고받아야 유닛이 얼마나 줄었는지 추적할 수 있다. 영상에 나오는 모든 비용 수치가 이 보고에서 나왔다.

## 1편 사례 1 — 비공개 LLM 호스팅

RunPod나 Hostinger 같은 호스팅 대신 Colab GPU에 오픈 모델을 올리는 사례다(1편 03:44). 작성자는 안전장치를 끈 비검열(abliterated) Qwen 14B를 골랐다.

- 필요한 GPU를 모르면 먼저 AI에게 "이 모델에 어떤 자원이 필요한지 알려 주고 붙여 넣을 프롬프트를 만들어 줘"라고 묻는다. 작성자는 24GB VRAM GPU를 받았다.
- 요청: 모델을 **비공개로** 올려 다른 사람이 접근하지 못하게 하고, 내 컴퓨터에 로컬 채팅을 열고, 초당 토큰 수를 추정해 줘.
- AI는 약 17 tok/s로 추정했고, 실제 화면에서는 30 tok/s가 찍혔다.

![영상 1편 05:00 화면. 브라우저에 Private cloud inference, ready라는 제목의 채팅 UI가 열려 있고, 아래 입력창과 함께 예시 질문 카드 세 개가 놓여 있다](/assets/img/posts/gemini-plan-colab-gpu/private-chat.png)

"UI를 더 보기 좋게 만들어 줘"라고 하면 Colab GPU까지 비공개 터널로 연결된 채팅 화면이 생긴다. 같은 GPU에 두 번째 모델을 올려 번갈아 쓰는 것도 가능했다. 두 모델을 띄워 두는 비용은 10분에 약 4센트였다(1편 05:38).

Colab에서 이런 모델을 돌려도 되는지는 [Colab 이용 제한](https://research.google.com/colaboratory/faq.html)과 모델 라이선스를 직접 확인해야 한다. 영상은 이 부분을 다루지 않는다.

## 1편 사례 2 — 녹음 파일 일괄 전사

작성자가 "매일 쓴다"는 사례다(1편 05:50).

![영상 1편 06:20 화면. raw_recordings 폴더의 녹음을 Google 클라우드 GPU에서 처리해 자막 파일로 만들라는 요청 아래, 파일 3개의 길이·실행 시간·속도·저장된 srt 파일 표와 gpu_export_1080p.mp4 행이 보인다](/assets/img/posts/gemini-plan-colab-gpu/transcribe.png)

> Take every recording inside my raw_recordings folder and process them on a Google cloud GPU. Transcribe each one into clean subtitle files, run a fast GPU 1080p video export, save the finished files into finished_media, shut the cloud GPU down automatically when done, and print a simple table showing each file, how fast it ran, and the total cost in cents.

화면을 보면 15GB VRAM 스타터 GPU(T4급)에서 90초 녹음이 6.9초, 49.5초 녹음이 2.5초 만에 `.srt`가 됐다. 내레이션은 "약 10초, 총 10센트"라고 말한다. 하지만 에이전트 작업 전체 시간은 화면에 `Worked for 9m 8s`로 찍혀 있다. GPU 실행 시간과 준비·업로드를 포함한 전체 시간은 다르다는 점을 기억해 두자.

## 1편 사례 3 — Blender 렌더를 영상 모델로 완성

Blender는 Python 코드로 장면을 만들 수 있어 LLM과 잘 맞는다. 문제는 렌더링이다. 작성자는 좋은 Mac도 4K 클립 하나에 몇 시간씩 걸린다며 이 작업을 Colab에 넘겼다(1편 06:53).

> Using my Google Cloud GPU, create a 5-second animated 3D frame in Blender where a flat architectural drawing transforms into a sunlit modern coffee shop.

여기에 "요청, 프레임 수, 총 렌더 시간, 비용 요약표"를 덧붙인다.

![영상 1편 08:20 화면. 120프레임 렌더가 끝나 5초 영상이 폴더에 내려받아졌고 렌더용 클라우드 GPU live-blender-demo가 꺼졌다는 메시지 아래, 평면 도면에서 건물 덩어리가 솟아오르는 거친 3D 렌더 영상이 재생 중이다](/assets/img/posts/gemini-plan-colab-gpu/blender-render.png)

결과는 120프레임, 약 2분 15초, 환산 약 63센트였다. 추가 청구는 없고 유닛에서 차감된다(1편 08:08).

이 거친 렌더를 **영상 모델의 참조 영상**으로 쓰면 완성 컷이 된다.

1. 내 컴퓨터에 Blender 앱과 **Blender MCP**를 설치한다.
2. **Higgsfield MCP**를 연결한다. connect를 누르고 브라우저에서 계정을 연동한다.
3. "Colab에서 렌더한 Blender 영상을 Higgsfield로 보내 MAGI-2의 참조 영상으로 써 줘. 카메라 궤적은 그대로 두고 아침빛이 드는 베이커리로 바꿔 줘"라고 요청한다.

![영상 1편 10:20 화면. MAGI-2가 Blender 영상을 참조해 다시 만든 결과로, 빵 진열대와 나무 카운터가 있는 따뜻한 베이커리 장면이 채팅에 표시돼 있다](/assets/img/posts/gemini-plan-colab-gpu/bakery.png)

작성자의 요령은 **싼 모델로 구도부터 맞추는 것**이다. MAGI-2처럼 저렴한 모델로 원하는 구도가 나오면, 그다음에 Seedance 2.5나 Kling 같은 비싼 모델로 다듬는다. Blender 렌더가 카메라 궤적과 공간 치수를 정해 주므로 "위에서 본 샷"처럼 앵글만 바꿔 달라는 요청도 장면을 유지한 채 처리된다(1편 10:39).

### 영상 모델 프롬프트는 공식 문서로 만든다

![영상 1편 11:30 화면. Seedance 2.5 API 문서의 파라미터 표로 model, mode(text-to-video, image-to-video, reference-to-video), prompt, duration, resolution, aspectRatio 행이 보인다](/assets/img/posts/gemini-plan-colab-gpu/seedance-docs.png)

1편 11:05에 나오는 요령이다. 새 채팅을 열고, 쓸 영상 모델의 공식 문서 링크를 붙인 뒤 *"이 모델에 맞춘 프롬프트를 만들어 줘"* 라고 한다. 문서에는 모드, 길이, 해상도, 화면비, 사운드 생성 여부 같은 파라미터가 다 적혀 있으므로 AI가 그 범위 안에서 프롬프트를 짠다. 예시인 토론토 드론샷은 "0~3초 상공에서 시작, 3~7초 하강…"처럼 초 단위로 나뉜 프롬프트로 돌아왔다.

![영상 1편 13:10 화면. Blender rendered on Colab GPU 표시가 붙은 토론토 도심 3D 렌더로, CN타워를 가까이서 내려다보는 드론 시점이다](/assets/img/posts/gemini-plan-colab-gpu/toronto.png)

## 2편 사례 4 — 흐린 영상을 4K 60fps로

![영상 2편 01:40 화면. 왼쪽 Original 270p 15fps, 오른쪽 Restored 4K 60fps로 같은 장면을 나란히 비교한다](/assets/img/posts/gemini-plan-colab-gpu/upscale-compare.png)

270p 15fps 클립을 4K 60fps로 복원했다. 2분이 채 안 걸렸고 1센트 미만이었다(2편 01:34). 프롬프트에서 품질 조건을 구체적으로 적는 게 핵심이다.

> Take the blurry clip in my old video folder and restore it to a sharp 4K at 60 frames per second. Use real AI upscaling and face restoration, rather than a basic resize, and smooth out the choppy motion between frames. Run this on my Google Colab GPU when resources are available.

"단순 리사이즈가 아니라 AI 업스케일과 얼굴 복원"이라고 못 박아야 그냥 해상도만 늘리는 결과를 피할 수 있다.

### GPU 슬롯이 없을 때

![영상 2편 02:50 화면. Gemini Agent 로그에 retry 1부터 retry 7까지 no GPU free, T4 slot found가 찍혀 있고, 그 위에 T4 GPU Connected 카드가 떠 있다](/assets/img/posts/gemini-plan-colab-gpu/gpu-retry.png)

1편 댓글에 많이 올라온 문제다. 요금제에 포함돼 있어도 수요가 몰리면 GPU가 바로 배정되지 않는다(2편 02:33). 이럴 때는 "10~15분 동안 재시도하면서 슬롯을 잡아 줘"라고 요청하면 된다. 화면에서는 7번째 시도에 T4를 잡았다.

## 2편 사례 5 — 음성 복제와 잡음 제거

ElevenLabs 같은 유료 서비스 대신 오픈소스 **Voice Studio**(OmniVoice 기반)를 Colab GPU에서 돌린다(2편 02:56). 30초짜리 목소리 샘플만으로 작성자 목소리를 복제했고, 배경음악에 묻힌 목소리는 40초 만에 분리했다. 둘을 합친 프롬프트는 이렇다.

> Take the noisy recording in my voice folder and separate my clean voice from the background music. Then open VoiceStudio, clone my voice from the 30-second sample into a saved profile, and have it read my script. Run this on my Google Colab GPU when resources are available. Save both clean audio files to my done folder and show me the time and cost in cents.

내레이션은 약 2센트라고 말하는데, 화면의 결과 카드(Colab · T4 GPU, demucs로 음성 정리 40초)는 합계를 `~0¢`로 표시한다. 어느 쪽이든 거의 공짜에 가깝다. 작성자는 **상업적 이용이 허락된 저장소인지 확인하고, 아니면 개인 용도로만 쓰라**고 당부한다(2편 04:36).

## 2편 사례 6 — 가로 영상 하나로 세로 쇼츠 3개

![영상 2편 06:20 화면. Gemini Agent 프롬프트 카드에 영상을 단어 단위로 전사하고 가장 완결된 장면 3개를 골라 세로 쇼츠로 자르고, 얼굴을 추적하고, 현재 단어를 강조한 굵은 자막을 넣고, Colab GPU에서 실행하라는 문장이 강조돼 있다](/assets/img/posts/gemini-plan-colab-gpu/shorts-prompt.png)

> Take the video in my video folder, transcribe it word-by-word, and pick the three strongest self-contained moments to cut into vertical shorts. Track my face so I stay centered in every frame and add bold, readable captions below my face with the active word highlighted. Run this on my Google Colab GPU whenever resources are available and save all three shorts to my finished folder and show me the time and cost.

두 가지 팁이 나온다(2편 05:06).

- 영상을 **Google Drive**에 올려 두면 Colab GPU로 옮기기가 쉽다.
- 작성자는 Gemini가 오디오를 파형 수준으로 봐서 숨소리와 말소리를 구분하므로 하이라이트를 잘 고른다고 말한다. 이건 작성자의 평가이고 따로 검증된 수치는 없다.

쇼츠 3개에 1센트 미만이 들었다. 영상이 길수록 전사·렌더 비용이 늘어난다.

## 2편 사례 7 — 기밀 문서 OCR과 익명화

화려하지 않지만 실무에 가장 가까운 사례다(2편 06:29). 계약서나 고객 송장을 채팅창에 바로 올리기 꺼려질 때, 파일을 Colab 쪽에서 Python으로 파싱하고 **이름부터 익명화**한다. 익명화한 상태로 AI 작업을 하고, 마지막에 실명을 되돌린다.

> Take the scanned invoices in this folder and read every page with AI text recognition, pulling out the vendor, date, line items, tax and total from each one. Check the math on every invoice, then run this on my Google Cloud GPU, so nothing goes to an outside website. Save one clean spreadsheet to my finished folder.

![영상 2편 07:43 화면. 위에 Colab GPU에서 실행해 외부 사이트로 아무것도 보내지 말라는 프롬프트, 아래 expenses_summary.csv 표에 Vendor, Date, Tax, Total 열과 거래처 10곳의 금액이 정리돼 있다](/assets/img/posts/gemini-plan-colab-gpu/invoice-csv.png)

1센트 미만이었다. 작성자는 사례 4~7을 합쳐도 약 5센트였다고 정리한다(2편 07:37).

"외부로 새지 않는다"는 말은 데이터가 **내 구글 계정 안에** 머문다는 뜻이다. 회사 자료라면 사내 보안 정책상 구글 클라우드에 올려도 되는지는 따로 판단해야 한다.

## 2편 사례 8 — 4K 영상 편집 전체를 Colab에

4분짜리 화면 녹화 영상을 편집부터 렌더까지 100% Colab에서 처리한 사례다(2편 07:56). 작성자는 편집을 AI에게 시키는 것보다 **4K를 감당할 장비**가 더 어렵다고 말한다. 오래된 노트북이면 4K 렌더에만 4~6시간이 걸린다는 것이다. 쓴 도구는 다음과 같다.

| 단계 | 도구 |
|---|---|
| NG 테이크 감지·트림 | Gemini |
| 오디오 개선 | Auphonic(유료, 저렴) 또는 오픈소스 |
| 화면 그래픽 카드 | HyperFrames(오픈소스) |
| B-roll 영상·이미지 | Higgsfield MCP(또는 영상 API 모음 서비스) |

요청은 녹화 파일을 지정하고 → Colab GPU에서 전사와 오디오 정리 → NG 테이크와 침묵 컷 → 화면의 민감 정보 블러 → HyperFrames로 동적 카드 추가 → Higgsfield로 B-roll 생성 → Colab에서 최종 렌더 순서로 적는다.

![영상 2편 11:30 화면. 단계별 비용 표. Stage 1 Mac에서 트랙 풀기 0.4초 0센트부터 Whisper large-v3 전사 32.9초, Demucs 음성 정리, 4K 업로드 399.2초, 민감 정보 스캔 419.4초, 6,165프레임 인코드 351.6초 등이 모두 L4 GPU로 적혀 있고, 합계는 1,565초 10.12센트다](/assets/img/posts/gemini-plan-colab-gpu/edit-stage-cost.png)

화면에 나온 단계별 표를 보면 L4 GPU에서 Whisper large-v3로 전사하고, Demucs로 음성을 정리하고, 4K 업로드·민감 정보 스캔·인코드를 거쳤다. GPU 세션 두 개를 합쳐 1,565초, **10.12센트**였다. 표 아래에는 "실패하거나 버린 앞선 시도 7번에 26센트가 더 들었다"는 문장도 보인다. 작성자 말대로 GPU 확보와 업로드 제한 때문에 몇 번 다시 해야 했고, 전체 과정은 몇 시간 걸렸다(2편 10:11).

T3 Code에는 플러그인이 기본으로 들어 있지 않다. 작성자는 Higgsfield 같은 MCP를 원래 제공자 앱(예: Claude 웹앱)에서 연결하면 T3 Code에서도 바로 쓸 수 있다고 설명한다(2편 09:10).

## 2편 사례 9 — Forma로 2D를 3D로, 3D를 4K 영상으로

1편에서 Blender 렌더를 보여 주자 더 보여 달라는 댓글이 많았다고 한다. 문제는 속도였다. Colab에서도 고품질 프레임 하나에 86초가 걸려 5초 4K 영상이면 최대 7시간이 걸린다(2편 12:14).

작성자가 찾은 해법은 오픈소스 **Forma**(현재 이름 Sculta 3D)다. Gemini가 방이나 제품의 정확한 치수를 적어 주면, Forma가 그걸 밀리초 단위로 깔끔한 3D 객체로 만든다. Forma 단계에는 GPU가 필요 없다고 한다. 전체 흐름은 다음과 같다.

**Forma(3D 객체) → Colab의 Blender(여러 앵글 촬영) → Higgsfield(실사화·애니메이션) → Colab(4K 업스케일)**

![영상 2편 13:20 화면. Gemini 프롬프트 카드에 Forma로 20x20 전시 부스를 설계하고, Blender on Colab으로 3D 스윕을 렌더하고, Higgsfield MCP로 동선 영상을 만들고 업스케일하라는 문장이 있다. 아래 forma, Blender · Colab, Higgsfield MCP 칩이 붙어 있다](/assets/img/posts/gemini-plan-colab-gpu/booth-prompt.png)

![영상 2편 13:38 화면. 왼쪽 FORMA + BLENDER 3D (COLAB GPU) 라벨 아래 VERGE AI 행잉 사인, 대시보드 벽, 키오스크 4개, 안내 데스크가 있는 회색 3D 부스 렌더, 오른쪽에 같은 부스를 실사 전시장 사진으로 바꾼 결과가 이어진다. 아래 Island booth, 20' x 20' (6.10 x 6.10 m) 치수 설명](/assets/img/posts/gemini-plan-colab-gpu/booth-result.png)

영상에 나온 예시는 다음과 같다.

- **전시 부스**: 행잉 사인, 디스플레이 벽, 키오스크 4개, 뒤쪽 라운지가 있는 20×20 부스를 Forma로 설계한다. 이어서 Blender on Colab으로 파노라마를 렌더하고, 실사 사진으로 바꾸고, Higgsfield로 걸어 들어가는 영상을 만들고, Colab에서 4K로 올린다.
- **부동산**: 2층 평면도를 Forma로 3D화하고 방별 앵글을 렌더한다. 주간 사진과 동선 애니메이션을 만들어 4K로 올린다. 도면의 배치가 그대로 유지된다.
- **가구 조립**: 설명서 사진을 바탕으로 패널, 선반, 문, 경첩을 모델링하고 단계별 조립 애니메이션을 만든다.
- **카페 인테리어와 제품 광고**: 공간을 한 번 렌더해 두고 세 가지 버전을 제안한다. 병의 거친 렌더를 고급 광고 컷으로 바꾼다.

## 영상에 나온 비용 모음

모두 영상에서 작성자 계정으로 측정한 값이다. 요금제 유닛에서 차감되며 실제 추가 청구는 없다.

| 작업 | 시간 | 비용 | 근거 |
|---|---|---|---|
| LLM 2개 띄워 두기 | 10분 | 약 4¢ | 1편 05:38 |
| 짧은 녹음 3개 전사 | GPU 실행 0.7~6.9초/파일 | 약 10¢(내레이션) | 1편 06:38, 화면 |
| Blender 5초(120프레임) | 약 2분 15초 | 환산 약 63¢ | 1편 08:08 |
| 270p → 4K 60fps | 2분 미만 | 1¢ 미만 | 2편 01:34 |
| 잡음 제거 + 음성 복제 | 40초~ | 약 2¢(화면 카드는 ~0¢) | 2편 04:05 |
| 쇼츠 3개 | — | 1¢ 미만 | 2편 06:07 |
| 송장 OCR | — | 1¢ 미만 | 2편 07:37 |
| 4분 4K 영상 편집·렌더 | GPU 1,565초 | 10.12¢(+실패분 26¢) | 2편 화면 |

## 따라 하기 전에 볼 것

- **유닛 양**: 위에 적었듯 공식 자료에 요금제별 숫자가 없다. 잔량 확인 프롬프트로 내 계정부터 본다.
- **어떤 MCP인지**: 공식 colab-mcp는 브라우저 세션에 붙는 방식이다. 런타임을 알아서 켜고 끄는 흐름을 원하면 쓰려는 MCP가 그걸 지원하는지 README로 확인한다.
- **백그라운드 실행은 Ultra만**: 하위 요금제는 작업하는 동안 기기를 켜 두어야 한다(1편 06:38).
- **라이선스와 이용 제한**: 비검열 모델, 음성 복제, 영상 생성 모두 Colab 이용 제한과 각 모델·저장소 라이선스를 따로 확인한다.
- **홍보 링크**: 두 영상 모두 설명란의 Higgsfield MCP 링크와 Gumroad 무료 키트(프롬프트 전문, MCP 설정 가이드)로 유도한다. 이 글의 영어 프롬프트는 영상 화면에 나온 문장을 옮긴 것이다. 화면에서 끝까지 보이지 않은 꼬리 부분(저장 위치, 비용 보고)은 내레이션으로 채웠다. 작성자는 영상의 프롬프트가 축약본이고 전문은 그 키트에 있다고 말한다.

작성자의 결론은 단순하다. 새 컴퓨터를 사기 전에, 이미 내고 있는 Gemini 요금제의 GPU부터 써 보라는 것이다. 영상의 비용 수치대로라면 일상 작업 대부분은 센트 단위로 끝나고, 한도를 넘어도 청구서가 날아오지 않는다.
