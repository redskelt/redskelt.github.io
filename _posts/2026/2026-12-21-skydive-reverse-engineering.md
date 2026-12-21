---
title: "Skydive는 OpenAI만 만들 수 있나 — 김플립의 Skydive 역공학 정리 (공식 발표 · 복제판 대조)"
date: 2026-12-21 18:40:39 +0900
categories: [AI]
tags: [Skydive, 컴퓨터유즈, OpenAI, WebRTC, 김플립]
---

김플립 채널이 12월 20일에 올린 18분 24초짜리 영상이다. 제목은 "화제의 chatGPT 스카이다이브 '난 여기서 역공학이라는 선택을 해버려'"다. OpenAI가 내놓은 컴퓨터 조작 에이전트 **Skydive**를 자기 맥에 깔린 앱을 직접 뜯어보며 분석한다. 묻는 건 하나다. **이건 OpenAI만 할 수 있는 기술인가?** 이번 주 [트렌딩 글]({% post_url 2026/2026-12-21-trending-weekly-1221 %})에서 Laya가 단독 포스트감 2위로 고른 영상이기도 하다.

영상 속 주장은 OpenAI 공식 발표 [Meet Skydive](https://openai.com/index/meet-skydive/)와 영상에 나온 오픈소스 복제판 세 개의 저장소로 확인했다(확인 시점 2026-12-21). 영상과 원문이 다른 곳은 본문에 따로 적었다. 출처를 찾지 못한 수치는 뺐다. 캡처는 모두 영상의 실제 프레임이고, 하단 자막은 잘라 냈다.

{% include video id="yX5wRZJfbLY" provider="youtube" %}

## 한 줄 요약

Skydive를 이루는 부품은 영상 통화 기술(WebRTC), 애플의 화면 캡처, 예전부터 쓰던 좌표 명령으로 모두 원래 있던 것이다. 빨라진 비결은 **짧게 말하고, 기다리지 않고, 다시 읽지 않는** 설계다. 그래서 소프트웨어로 지키는 해자(경쟁자가 넘기 힘든 벽)는 거의 없고, 남은 차이는 서버 GPU를 얼마나 태우느냐, 곧 **돈**이라는 결론이다.

## Skydive는 무엇이고 얼마나 빠른가

Skydive는 말이나 글로 지시하면 AI가 내 화면을 실시간으로 보면서 마우스와 키보드를 직접 움직이는 기능이다. 공식 발표에 따르면 화면 위에 동그라미나 메모를 그릴 수도 있고, 메시지 전송이나 파일 영구 삭제 같은 동작 직전에는 몇 초 멈춘다. 사용자가 마우스를 움직이면 사람이 우선이다.

![60초 클릭 테스트 비교 화면. ChatGPT Computer Use는 분당 12.7회 · 평균 반응 4,490ms, Skydive(Default)는 211회 · 273ms, Skydive(Fastest)는 318회](/assets/img/posts/skydive-reverse-engineering/click-test.png)

영상(1:49)은 속도 차이를 60초 동안 화면에 뜨는 네모를 클릭하게 하는 테스트로 보여 준다. 화면에 나온 것은 OpenAI 발표가 아니라 X에 올라온 다른 사람의 측정이다. 기존 ChatGPT 컴퓨터 유즈는 1분에 12번 남짓 누르고 한 번 반응하는 데 4초 넘게 걸리는데, Skydive 기본 모드는 210번 안팎에 0.28초 정도다.

OpenAI가 공식으로 밝힌 숫자는 이렇다.

| 공식 발표의 주장 | 내용 |
|---|---|
| 반응 속도 | 새 정보를 보고 클릭하기까지, 기존 컴퓨터 유즈(GPT-6.1 Terra, Fast 등급) 대비 **Default 17배, Fastest 26배** |
| 작업 시간 | OSWorld 2.1 기준 작업당 약 2분(기존 11분), 정확도는 비슷 |
| 서비스 대상 | Pro(유럽경제지역 · 영국 · 스위스 제외)와 Business Premium |

영상이 말하는 "26배"는 이 반응 속도 비교의 Fastest 수치다.

**영상과 공식 발표가 다른 곳**

- 영상(1:17)은 Skydive가 ChatGPT 맥 앱과 **Codex 데스크톱 앱**에 들어갔고 아직 맥만 지원한다고 말한다. 공식 발표는 ChatGPT 데스크톱 앱 기능으로 소개하고, Codex는 사용량 한도를 함께 나눠 쓴다는 대목에만 나온다. 또 **12월 18일 업데이트로 Windows용 ChatGPT 데스크톱 앱에도 나왔다**고 적혀 있다. 영상은 12월 20일에 올라왔지만 그 전에 찍은 것으로 보인다.
- 영상은 Skydive에 들어간 모델이 10월에 나온 GPT-6.1 Terra라고 추정한다(본인 표현으로 "뇌피셜"). 공식 발표는 "GPT-6 모델 계열"이라고만 쓰고, 안전성 부록을 GPT-6.1 Terra 시스템 카드에 둔다. 추정과 어긋나지는 않지만 명시된 사실은 아니다.

## 옛 방식: 사진을 찍어 문자로 묻기

![기존 컴퓨터 유즈 구조도. 내 맥, 중간의 프로그램, AI 서버가 점선으로 이어져 있고 사진을 보내고 답을 받는 왕복을 반복한다](/assets/img/posts/skydive-reverse-engineering/old-computer-use.png)

Claude든 ChatGPT든 지금까지의 컴퓨터 유즈는 구조가 같다(2:26). 화면을 사진으로 찍어 AI에게 보내고, AI가 "이 좌표를 클릭해"라고 위치를 불러 주면, 중간에 낀 프로그램이 대신 누른다. 잘 눌렸는지 보려면 또 찍어서 또 보낸다. 그리고 요청할 때마다 지금까지의 대화와 새 사진을 통째로 다시 보내고, AI는 처음부터 다시 읽는다.

김플립의 비유는 멀리 있는 친구에게 문자로 사진을 보내 가며 길을 안내하는 것이다. 틀린 말은 안 하지만 느리다. 그리고 영상이 꼭 기억해 두라고 하는 점이 있다. **AI는 직접 누르지 않는다.** 위치를 불러 줄 뿐이고, 누르는 건 다른 프로그램이다. 이 말은 뒤에서 반전으로 다시 나온다.

## 뜯어본 Skydive: 통로 · 눈 · 시간 · 손 · 귀

ChatGPT 맥 앱 안에는 앱이 하나 더 들어 있다. `Skydive.app`이다(3:24). 같은 ChatGPT 앱 안에 옛 방식의 컴퓨터 유즈 앱도 나란히 있어서 둘을 비교하기 좋았다고 한다. 영상에 따르면 출시 당일 같은 방식으로 앱을 분석해 결과를 올린 개발자가 있었고, 김플립이 자기 맥에서 확인해 보니 결과가 일치했다.

핵심 차이는 **누가 진행하느냐**다. 옛 방식은 진행자가 내 맥에 있었다. 맥의 프로그램이 스크린샷을 챙겨 서버에 묻고, 서버는 물을 때만 답한다. Skydive는 진행자가 서버에 있다. 맥 앱은 화면과 목소리를 계속 흘려보내기만 하고, 서버가 그걸 보다가 명령을 먼저 내려보낸다. 사진 찍어 전문가에게 문자로 묻던 방식이, 전문가가 원격으로 내 화면을 계속 보며 조종하는 방식으로 바뀐 셈이다.

### 통로: 편지에서 영상 통화로

![터미널 화면. Skydive.app 안의 Frameworks 폴더에 LiveKitWebRTC.framework가 있고, strings로 찾은 주소 https+skydive-v1://chatgpt.com/realtime/sd가 보인다. 아래에 WebRTC = 영상통화 기술, LiveKit 오픈소스 카드](/assets/img/posts/skydive-reverse-engineering/livekit-realtime.png)

앱 안에 통째로 들어 있는 부품이 `LiveKitWebRTC.framework`다(5:22). WebRTC는 Zoom이나 Google Meet 같은 영상 통화가 쓰는 기술이고, LiveKit은 WebRTC를 쉽게 쓰게 해 주는 오픈소스 프레임워크다. 연결 주소도 앱에 박혀 있다. `chatgpt.com/realtime/sd`다. 영상은 이 실시간 API가 개발자에게 공개된 것이 아니라 Skydive 전용 비공개 API로 보인다고 말한다. 규격은 영상이 H.264, 소리는 Opus(Claude Opus가 아니라 통화용 음성 압축 방식)다.

![터미널에서 strings Skydive로 찾은 신호 이름 computer.commands, computer.command.results, computer.safety.started, computer.safety.finished. 아래 그림에서 computer.commands가 OpenAI 서버에서 맥 앱으로 내려온다](/assets/img/posts/skydive-reverse-engineering/computer-commands.png)

한 번 연결해 두고 화면과 목소리를 계속 흘려보내는 영상 통화이고, 그 연결에 오가는 신호 이름도 앱 안에 있다. 서버에서 내려오는 명령 묶음이 `computer.commands`, 맥 앱이 실행하고 돌려보내는 결과가 `computer.command.results`다.

화면을 계속 스트리밍하면 데이터가 많지 않을까? 영상 압축은 매번 화면 전체가 아니라 바뀐 부분만 보내고, 컴퓨터 화면은 대부분 가만히 있다. 영상은 Zoom 공식 안내를 근거로 든다. [Zoom 대역폭 안내](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0060748)에는 화면 공유만 할 때 50~75kbps, 1080p 영상 통화는 3.8Mbps(업로드)로 적혀 있다. 대략 50분의 1이다.

### 눈: AI는 1초에 몇 장을 볼까

영상에 따르면 앞의 개발자가 반응 속도를 재 보니 AI가 1초에 구별해 보는 프레임은 3~5장 정도였다(7:41). 비교 대상으로 든 Google Gemini Live API는 [공식 문서](https://aistudio.google.com/docs/live-api)에 영상 입력이 "초당 1프레임 이하(JPEG)"로 적혀 있다.

왜 영상을 통째로 보지 않을까? 모델은 영상을 그대로 못 보고, 사진으로 푼 다음 작은 조각으로 잘라 토큰으로 읽는다. 영상의 예로는 32픽셀 조각이면 1280×800 화면 한 장이 1,000조각이다. 1초에 몇 장이면 수천 조각을 읽어야 하니, 보내는 쪽은 가벼워도 **받는 쪽 서버 GPU가 쉬지 않고 돈다.** 이게 뒤에 나올 돈 이야기의 핵심이다.

### 시간: 시계 초침의 비밀

![터미널에서 찾은 메모 양식. Date, Time, Monotonic time, Frame time, Round-trip time, Held modifiers, Confirmed commands, recent_commands 항목](/assets/img/posts/skydive-reverse-engineering/memo-format.png)

발표에서 가장 신기했던 장면은 AI가 그린 시계의 빨간 초침이 실제 시간에 맞춰 움직이는 것이었다(8:41). 앱 안에 그 단서가 있다. AI에게 영상과 함께 매번 붙여 보내는 **메모 양식**이다. 날짜, 시각, 이 화면이 찍힌 시각, 통신 왕복 시간, 지금 누르고 있는 키, 방금 실행한 명령이 들어 있다. 그리고 AI가 쓸 수 있는 명령 중에 "이 시각까지 기다려"(`wait TIMESTAMP`)가 있다. AI는 장면이 몇 시 몇 초 것인지, 통신이 얼마나 늦는지를 글로도 받기 때문에, 정확한 순간까지 기다렸다가 움직일 수 있다.

### 손: 반전, 여전히 좌표다

![반전: 여전히 좌표. strings로 찾은 명령 설명 Use wait TIMESTAMP, Use move X,Y [SPEED], Coordinates are pixels in the image. 아래에 click, scroll, wait 태그](/assets/img/posts/skydive-reverse-engineering/move-xy.png)

AI가 맥 앱에 보내는 명령도 앱 안에 그대로 적혀 있다(9:17). `move X,Y`, 클릭, 스크롤, 기다리기, 모두 글자 한 줄짜리 명령이고, 좌표는 "이미지 속 픽셀"이라고까지 적혀 있다. **옛 방식과 똑같이 AI는 좌표를 부르고, 누르는 건 맥 앱이다.**

![Skydive 타임라인 그림. Live Video와 Live Audio가 끊김 없이 흐르는 동안 Model 줄에 Action이 여러 번 끼어든다](/assets/img/posts/skydive-reverse-engineering/async-stream.png)

달라진 건 박자다. 명령이 한 줄씩 나오는 대로 바로 실행되고, 그 사이에도 영상은 계속 들어간다. 개발 용어로 비동기, 서로 기다리지 않고 동시에 돈다. 화면이 바뀌어 쓸모없어진 명령을 버리는 장치도 있고, 발표에서 화면에 동그라미 치고 체크리스트를 그리던 것도 선 · 원 · 글자 같은 그리기 명령이다. Gmail 보내기 직전 몇 초 멈추던 것도 확인 카운트다운 명령이 따로 있다.

### 귀: 침묵을 기다리지 않는다

기존 음성 AI는 무전기 같았다(10:13). 내가 말을 멈추고 조용해지면 그제야 말이 끝났다고 보고 움직인다. Skydive도 목소리를 글자로 받아 적지 않고 소리 그대로 모델에 넣는 점은 기존 음성 모드와 같다. 다른 건 **듣는 동시에 움직인다**는 점이다. "메일 하나 써서 제목은…" 하고 말하는 동안 이미 Gmail을 여는 명령이 나간다.

## 26배의 비밀 세 가지

정리하면 연결은 영상 통화 기술, 화면은 애플이 제공하는 캡처 기능, 손은 원래 하던 좌표 명령이다. 하나하나는 이미 있던 것이다. 그럼 어떻게 빨라졌나. 영상(11:00)은 세 가지로 정리한다.

1. **짧게 말한다.** 생각을 늘어놓지 않고 `move 640 360`처럼 명령 한 줄만 쓴다. 출력을 극단적으로 줄였다.
2. **기다리지 않는다.** 명령이 나오는 대로 바로 보내고, 그동안에도 화면 입력은 비동기로 계속 들어간다.
3. **다시 읽지 않는다.** 매번 처음부터 사진을 보내지 않고, 열어 둔 연결에 새 화면만 덧붙인다.

김플립의 표현으로는 "라이브 스트리밍 AI"다. 반대편에서 AI가 내 화면 라이브 방송을 보면서 조종하는 느낌이다. 새로운 건 이걸 끊김 없이 엮은 설계, 그리고 그 영상을 받아 0.2초 안에 판단하도록 튜닝한 서버와 모델 쪽이라고 본다.

## 하루 만에 나온 복제판 세 개

원리가 새롭지 않으니 따라 하는 사람도 바로 나왔다(12:04). 영상이 소개한 세 개를 저장소로 확인했다.

![X 게시물. @WalidBou07이 OpenAI Skydive로 Skydive를 역공학해 30분 뒤 오픈소스 대안을 만들었다며 Freefall을 소개한다. built with Astra 6.3 and Fable 5.2](/assets/img/posts/skydive-reverse-engineering/freefall.png)

| 복제판 | 영상의 설명 | 저장소에서 확인한 것 |
|---|---|---|
| [Freefall](https://github.com/walidboulanouar/freefall) | 원리가 아니라 **경험**을 따라 했다. 영상을 흘려보내지 않고 화면이 바뀔 때만 보낸다. Esc 두 번이면 멈춘다. 빠른 판단에 가벼운 모델(README 예시는 Claude Haiku)을 쓴다 | macOS 14 이상. 바뀐 프레임만 축소해 시각을 찍어 보내고, Live 모드에서는 말하는 동안 초당 1장 정도다. "Esc 두 번이면 전부 멈춘다"는 문구 그대로. 큰 모델은 계획만 하고 빠른 판단은 별도 모델에 넘긴다. Haiku는 기본값이 아니라 CLI 예시에 나온다. 모델은 고르기 나름이다(OpenAI · Anthropic · Gemini · Ollama 등). 30분 만에 만들었다는 이야기는 README가 아니라 X 게시물에 있다 |
| [Opensky](https://github.com/saadkamal/opensky) | **원리**까지 따라 했다. Gemini Live API에 목소리와 화면을 계속 흘려 넣는다. 말이 끝나고 1초 남짓이면 움직인다 | macOS · Windows · Linux 배포판이 있다. Gemini Live 연결 하나로 목소리와 화면을 같이 보내고, 화면 변화는 "약 1초에 한 번" 확인한다. 실측 중앙값은 말이 끝나고 첫 동작 요청까지 Gemini 4 Live 기준 1.31초다 |
| [opendyv](https://github.com/OttoOps/opendyv) | 김플립이 뜯어본 **통신 규약을 그대로 다시 짜서**, 리눅스와 윈도우에서 OpenAI의 진짜 Skydive 서버에 붙는다 | Rust로 짠 네이티브 클라이언트다. README에 "Skydive 통신 규약을 macOS 전용 Skydive.app에서 역공학했다"고 적혀 있다. 화면을 H.264로 WebRTC에 실어 보내고 DataChannel로 명령을 받는다. 인증은 ChatGPT · Codex 로그인 토큰을 쓰고, 연결 주소는 `chatgpt.com/realtime/sd`다. 상태는 초기 프로토타입(0.x)이다 |

![Opensky 문서의 How fast is Opensky? 부분. Gemini Live로 여덟 번 시험해 말이 끝나고 0.91~1.58초 안에 첫 동작이 준비됐다는 문장이 강조되어 있다](/assets/img/posts/skydive-reverse-engineering/opensky.png)

![opendyv README. Linux(Wayland · X11), Windows, macOS용 OpenAI Skydive 네이티브 Rust 클라이언트이고, Skydive 통신 규약을 macOS 전용 Skydive.app에서 역공학했다는 문장이 강조되어 있다](/assets/img/posts/skydive-reverse-engineering/opendyv.png)

opendyv를 보면 맥 앱 자체는 하루 만에 다시 짤 수 있는 껍데기에 가깝다는 게 영상의 판단이다. 덧붙이자면 opendyv처럼 비공식 클라이언트로 공식 서버에 붙는 방식은 OpenAI가 허용한 사용법이 아니다. 쓰기 전에 약관을 먼저 확인하는 게 좋다.

## 진짜 문제는 돈

![OpenAI 발표 페이지의 사용량 표. Pro 100 주 5시간, Pro 200 주 10시간, Pro 500(Default) 주 25시간, Pro 500(Fastest) 주 2.7시간, Business Premium 주 5시간](/assets/img/posts/skydive-reverse-engineering/pricing.png)

Skydive는 따로 돈을 받지 않고 ChatGPT · Codex와 사용량을 나눠 쓴다(13:36). 공식 발표의 표는 사용량을 전부 Skydive에만 쓴다고 칠 때의 주간 시간이다. 영상이 짚은 대목은 가장 비싼 Pro 500에서 Fastest(26배) 모드를 쓰면 **일주일에 2.7시간, 곧 2시간 42분**이라는 점이다. 하루로 나누면 23분쯤이고, 말하지 않고 켜 두기만 해도 사용량이 깎인다.

왜 이렇게 비싼가. 앞에서 본 그대로다. 보내는 쪽은 가볍지만 서버의 AI는 매초 수천 조각을 읽고 0.2초 안에 판단해야 한다. 영상에 따르면 발표 마지막에 OpenAI 쪽도 계산이 꽤 드는 편이라고 직접 말했다.

김플립은 여기서 의문을 던진다. 개발자는 이미 터미널에서 에이전트를 쓰니 이 기능이 그렇게 필요하지 않고(Codex CLI에서는 Skydive가 안 되고 API도 막혀 있다고 말한다), 비개발자 중에 월 500달러를 내고 하루 23분을 쓸 사람은 많지 않을 것이다. 컴퓨터 사용이 어려운 사람에게는 고마운 기능이라는 점은 인정하지만, 지금 가격표로는 "매일 켜 두는 비서라기보다 아주 비싼 시연"에 가깝다고 본다.

## 결론: 해자는 소프트웨어가 아니라 GPU

그럼 비싸도 OpenAI만 할 수 있다면 낼 수밖에 없다. 영상의 답은 "그것까지는 아니다"이다(15:54).

- 빠른 모델은 다들 있다. Claude라면 Haiku, Google이라면 Flash다. 큰 모델로는 초당 몇 장씩 들어오는 화면을 따라갈 수 없으니 빠른 모델을 붙인 것이다.
- 영상을 계속 받아 주는 서버 쪽도 다른 연구소가 이미 갖고 있다. Google은 Gemini Live로 실시간 영상을 받는 API를 공개해 두었고, Opensky가 그걸로 거의 같은 방식을 따라 했다.
- 차이는 1초에 몇 장을 보여 주느냐(Gemini Live는 초당 1장 이하), 누가 그래픽 카드를 더 태우느냐다. 결국 돈 문제다.

김플립의 개인적인 의견도 하나 덧붙는다. Skydive는 **과도기 앱**이라는 것이다. 사람을 위해 만든 화면을 AI가 흉내 내며 클릭하는 방식인데, 에이전트가 컴퓨터를 다 쓰게 되면 API나 MCP, CLI로 바로 통신하면 된다. 영상 편집도 프리미어를 쓸 필요 없이 에이전트가 직접 편집해 결과만 보여 준다. 내연기관에서 전기차로 바로 못 넘어가 하이브리드가 있듯, 이런 앱이 그 사이 다리 역할을 할 거라는 결론이다.

## 같이 볼 영상

같은 주에 코드팩토리가 올린 Skydive 시연 영상은 Skydive로 "무엇을 할 수 있나"를 보여 준다. 말로만 스프레드시트 · 문서 · 슬라이드 · Canva 작업을 시키는 영상이다. 김플립 영상이 "어떻게 돌아가나"라서 둘을 같이 보면 좋다.

{% include video id="5lp-J5XDZ9w" provider="youtube" %}
 다른 영상들은 [12월 21일 트렌딩 글]({% post_url 2026/2026-12-21-trending-weekly-1221 %})에 모아 두었다.
