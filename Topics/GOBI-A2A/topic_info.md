# GOBI-A2A Topic Info

**방법론**: VibeLearn AI v2.0
**생성일**: 2026-11-29 04:41:00 (America/Los_Angeles)
**상태**: 진행 중

## Topic 기본 정보

**Topic 이름**: GOBI-A2A

**설명**: gobi-a2a가 로컬 코딩 에이전트를 A2A 프로토콜과 HTTPS 터널을 통해 Gobi 앱에 연결하는 구조를 배우고, Windows에서 설치·실행·실제 작업 위임까지 실습한다.

**학습 목적**:
- 제품의 쓰임과 구성 요소, 보안 경계를 이해한다.
- 제품 개요와 소스코드 분석을 실습과 병행해 설치 및 운영 방법을 익힌다.
- 다른 학습자도 재현할 수 있는 문서와 이후 영상 제작에 쓸 캡처·구성 자료를 만든다.

**예상 기간**: 1주 (2026-11-29 방송에서 첫 세션 2시간, 2026-12-06까지 문서와 영상 제작 자료 정리)

## 학습 목표

- [ ] gobi-a2a의 목적, A2A 요청 흐름, Gobi harness와 로컬 에이전트의 관계를 설명할 수 있다.
- [ ] 저장소 구조와 `main.py`, `config.py`, `gateway.py`, `auth.py`, `service.py`, `agents/claude.py`의 책임을 근거와 함께 정리할 수 있다.
- [ ] Windows 환경에서 사전 조건을 확인하고 저장소 기반 설치·실행 절차를 재현할 수 있다.
- [ ] HTTPS 터널과 bearer token을 안전하게 설정해 Gobi 앱에 Remote agent worker를 연결하고, 격리된 테스트 작업을 위임해 결과를 확인할 수 있다.
- [ ] 학습 가이드·문제 해결 기록·WorkLog와 영상용 장면 순서 및 보안 검토된 캡처 목록을 완성할 수 있다.

## 학습 대상과 산출물 수준

실습 문서는 IT 경험 유무와 관계없이 AI로 무언가를 만들어 보고 싶은 빌더스라운지 멤버가 대상이다. Windows 화면에서 어디를 열고 무엇을 입력하는지, 어떤 결과가 나오면 성공인지, 막히면 무엇을 확인하는지 단계별로 적는다. 코드와 프로토콜의 세부 설명은 더 알아보고 싶은 멤버를 위한 참고로 둔다.

영상은 빌더스라운지 밖의 유튜브 시청자도 대상으로 한다. Gobi나 A2A를 처음 듣는 시청자에게 먼저 쓰임을 설명하고, 같은 샘플 파일의 요청과 결과를 보여 준다. 기술 용어는 처음 나올 때 쉬운 말로 풀이하고 화면에서 봐야 할 부분을 자막이나 확대 화면으로 짚는다.

## 학습 환경

**운영 체제**: Windows (현재 PC 환경; 세부 버전은 첫 세션에서 확인)

**도구 및 기술 스택**:
- PowerShell, Git, Python/uv (설치 여부와 버전은 실행 전 확인)
- Gobi 앱과 Gobi Personal agent
- Claude Code를 우선 실습 대상으로 사용 (방송 Rundown과 저장소 README에서 기본 활성으로 안내)
- Tailscale Funnel 또는 Cloudflare Quick Tunnel (설치 상태와 선택지는 실습 전 확인)
- gobi-a2a 공식 저장소 및 A2A 프로토콜 문서

## 사전 지식

**필수**:
- Windows에서 터미널을 열고 명령을 실행할 수 있음
- Gobi 앱에 로그인해 Personal agent를 사용할 수 있음

**권장**:
- Git clone, Python 환경, HTTP/HTTPS, JSON-RPC, bearer token의 기초
- 사전 지식 보유 여부는 아직 확인되지 않음. 필요한 개념은 Roadmap에서 실습 직전에 짧게 다룬다.

## 참조 자료

- [gobi-a2a 공식 저장소 README](https://github.com/gobi-ai/gobi-a2a) — 제품 범위, macOS 빠른 시작, 모든 OS 수동 실행, 아키텍처 및 코드 구성
- [gobi-a2a 코드](https://github.com/gobi-ai/gobi-a2a/tree/main/gobi_a2a) — gateway, auth, config, service 및 Claude executor 분석
- [gobi-a2a 문서](https://github.com/gobi-ai/gobi-a2a/tree/main/docs) — 연결, 설정, 문제 해결, 프로토콜 절차 확인
- [A2A Protocol](https://a2a-protocol.org/) — 프로토콜 용어와 상호 운용성 확인
- 방송 계획은 [[Roundup/2026-11-22 - Live38 Weekly Rundown#1부: 첫 번째 실험|Live38 Rundown의 1부 커버리지]]를 기준으로 한다.

## 학습 방식과 일정

**방식**: VibeLearn AI의 공부+실습 병행. 제품과 보안 경계를 먼저 이해하고 설치를 준비한다. 설치 후에는 코드와 실행 흐름을 조사하고, 조사한 내용을 바로 검증하는 실습을 반복한다.

**기간 기준**: 2026-11-29부터 2026-12-06까지 1주. 오늘은 방송에서 가능한 첫 설치·분석·실행·위임을 수행하고, 이후 남은 시간에 문서와 영상 제작 자료를 정리한다. 첫 방송 세션은 2시간이며, 후속 세션의 가용 시간은 당일 Daily Learning에서 확인한다.

**캡처 원칙**: 영상에 필요한 화면은 단계별로 캡처하되, 토큰, 공개 터널 주소, 개인 경로·계정 정보가 보이는 화면은 촬영하지 않는다. 자격 증명을 입력하거나 복사하는 단계에서는 화면 캡처를 멈추고, 공유 가능한 테스트 폴더에서 실습한다.
