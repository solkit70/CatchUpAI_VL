---
title: "gobi-a2a는 무엇이고 언제 쓰면 좋을까?"
source: https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae
author:
  - Codex
created: "2026-11-29 05:38:44"
tags:
  - gobi-a2a
  - vibelearn-ai
  - builders-lounge
---

## 한 문장으로 이해하기

**gobi-a2a는 Gobi 앱에서 내 Windows PC의 Claude Code에 일을 맡길 수 있게 연결해 주는 프로그램입니다.** 예를 들어 휴대폰에서 “PC에 준비한 데모 파일을 읽고 핵심을 세 줄로 정리해 줘”라고 요청하는 상황을 생각해 보세요. Gobi 앱에 요청을 입력하면 PC의 Claude Code가 파일을 읽고, 처리 결과를 앱에서 받아보는 흐름입니다. 이 파일 요약은 다음 실습에서 확인할 예입니다. [공식 README의 연결 구조](https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae#architecture)

> Unified gateway serving local coding agents over the official A2A protocol.

공식 README 첫 문장의 ‘gateway(게이트웨이)’는 여기서 **앱의 요청을 받아 PC의 에이전트에 전달하는 프로그램**을 뜻합니다. **Gobi 앱**은 요청을 쓰고 결과를 보는 곳, **gobi-a2a**는 요청이 지나가는 통로의 PC 쪽 입구, **Claude Code**는 실제로 파일을 읽고 작업하는 도구입니다. **A2A**는 서로 다른 앱과 에이전트가 요청과 작업 상태를 주고받는 통신 규칙입니다. [공식 README](https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae)

## Gobi CLI와 gobi-a2a는 무엇이 다른가요?

| 비교 | Gobi CLI | gobi-a2a |
|---|---|---|
| 어디에서 시작하나요? | 내 PC의 터미널에서 `gobi` 명령을 입력합니다. | Gobi 앱에서 내 PC의 에이전트에게 요청을 보냅니다. |
| 누가 일을 하나요? | Gobi 서비스가 글 조회 같은 요청을 처리하고 CLI가 결과를 표시합니다. | 내 PC의 gobi-a2a가 요청을 받아 Claude Code에 전달합니다. Claude Code가 배정된 작업을 합니다. |
| 어떤 때 쓰나요? | 빌더스라운지 Space 글을 읽거나 Vault를 동기화할 때 씁니다. | 내 Windows PC에 준비한 샘플 파일을 읽고 요약하도록 Gobi 앱에서 부탁할 때 씁니다. |
| 결과는 어디에서 보나요? | 명령을 실행한 터미널에서 봅니다. | 요청을 보낸 Gobi 앱에서 봅니다. |

지금 쓰는 Gobi CLI로는 터미널에서 Gobi의 글과 Vault를 다룰 수 있습니다. gobi-a2a를 연결하면 Gobi 앱에서 내 PC의 코딩 에이전트에도 일을 맡길 수 있습니다. [Gobi CLI 공식 문서](https://github.com/gobi-ai/gobi-cli), [gobi-a2a 연결 구조](https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae#architecture)

### 두 요청이 오가는 길

```mermaid
flowchart TB
    subgraph CLI["Gobi CLI로 Space 글 읽기"]
        direction LR
        Terminal["PC 터미널의 Gobi CLI"] <-->|"명령과 조회 결과"| Service["Gobi 서비스"]
    end
    subgraph A2A["gobi-a2a로 PC 파일 요약 맡기기"]
        direction LR
        App["Gobi 앱"] <-->|"작업 요청과 결과"| Relay["Gobi 클라우드와 연결 통로"]
        Relay <-->|"작업 요청과 결과"| PC["내 PC의 gobi-a2a → Claude Code"]
    end
```

위쪽은 터미널에서 명령을 실행하면 Gobi 서비스가 응답하는 흐름입니다. 아래쪽은 Gobi 앱의 요청이 Gobi 클라우드와 HTTPS 연결 통로를 거쳐 내 PC에 도착하는 흐름입니다. PC 안에서는 **gobi-a2a가 요청을 받아 Claude Code에 넘기고**, 작업 결과는 같은 통로를 거쳐 앱으로 돌아옵니다. [Gobi CLI 공식 문서](https://github.com/gobi-ai/gobi-cli), [gobi-a2a 연결 구조](https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae#architecture)

## 쓰면 어떤 점이 좋은가요?

| 상황 | 기대할 수 있는 이점 |
|---|---|
| PC 앞에 앉아 있지 않을 때 PC의 작업이 필요해요. | PC와 연결 프로그램이 켜져 있다면 Gobi 앱에서 PC 쪽 에이전트에 일을 부탁하고 결과를 볼 수 있습니다. |
| PC에 있는 프로젝트를 두고 AI에게 물어보고 싶어요. | 에이전트가 읽을 수 있도록 준비한 파일을 바탕으로 요청할 수 있습니다. 예를 들어 프로젝트 안내문을 읽고 “이 프로젝트가 하는 일을 한 문단으로 설명해 줘”라고 맡기는 식입니다. |
| 첫 결과를 보고 같은 요청을 이어가고 싶어요. | 결과를 앱에서 본 다음 “세 줄로 줄여 줘”처럼 후속 질문을 하는 흐름을 연습할 수 있습니다. |

이런 이점은 **작업할 재료나 도구가 내 PC에 있고, 요청과 결과는 Gobi 앱에서 다루고 싶을 때** 가장 뚜렷합니다. 예를 들어 질문에 답하는 데 필요한 정보를 이미 채팅에 모두 적을 수 있다면, 일반 채팅에서 바로 물어보는 편이 간단합니다. 위 표는 공식 문서에 나온 연결 방식으로부터 도출한 활용 예이며, 이번 Windows 실습의 성공 결과와는 구분합니다. [Gobi 앱 연결 안내](https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae#connecting-to-gobi-app), [연결 구조](https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae#architecture)

## 시작 전에 알아둘 것

원격으로 부탁하려면 PC가 켜져 있고 연결 프로그램이 실행 중이어야 합니다. Gobi 앱에는 PC로 이어지는 HTTPS 주소와 연결 토큰이 필요합니다. 토큰은 연결에 쓰는 비밀번호처럼 다루고, 첫 실습에는 공유해도 되는 샘플 파일 하나를 사용합니다. [공식 연결 안내](https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae#connecting-to-gobi-app)

‘내 PC에서 작업한다’는 말은 코딩 에이전트가 내 PC에서 실행된다는 뜻입니다. Gobi 연결 경로에는 클라우드가 포함되므로, 파일 내용과 결과가 모두 PC 안에만 머문다고 가정하면 안 됩니다. 사용 가능한 에이전트와 도구 권한도 설정에 따라 달라집니다. 이번 입문 실습은 공식 저장소에서 기본 활성화된 Claude Code로 진행합니다. [연결 구조](https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae#architecture), [지원 에이전트](https://github.com/gobi-ai/gobi-a2a/tree/c50556ae9277f0a3d2e0040b564dc01ea76469ae#supported-agents)

## 다음 실습에서 무엇을 확인하나요?

이번에는 Windows에 설치한 뒤 연결 프로그램이 응답하고 Claude Code의 연결 안내 정보가 조회되는 것까지 확인했습니다. 다음에는 Gobi 앱에서 “데모 파일을 읽고 핵심을 세 줄로 알려 줘”라고 요청합니다. 결과가 앱에 돌아오고 원본과 비교했을 때 내용이 맞으면 첫 작업 위임이 성공한 것입니다. [실습용 샘플 파일](../../04-Remote-Agent-Lab/examples/demo-note.txt)
