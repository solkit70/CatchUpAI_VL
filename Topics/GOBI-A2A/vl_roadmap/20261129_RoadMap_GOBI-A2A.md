# GOBI-A2A 학습 로드맵

**생성일**: 2026-11-29 04:41 (America/Los_Angeles)
**방법론**: VibeLearn AI 2.0
**기간**: 1주 — 2026-11-29부터 2026-12-06까지
**상태**: 사용자 승인 완료 (2026-11-29). 첫 방송 세션 종료. iPhone 앱의 Remote agent 진입 방법 확인 후 재개.

## 학습 개요

### Topic 소개

> “Unified gateway serving local coding agents over the official A2A protocol.” ([gobi-a2a README](https://github.com/gobi-ai/gobi-a2a))

이 한 문장은 gobi-a2a를 코딩 에이전트 자체가 아니라, 에이전트를 A2A로 연결하는 gateway로 규정한다. 따라서 학습에서는 에이전트 기능만 보지 않고 gateway·터널·인증 경계까지 확인한다.

gobi-a2a는 로컬 코딩 에이전트를 A2A 프로토콜을 통해 원격 호출할 수 있게 하는 gateway다. 공식 저장소 README는 Gobi 앱 또는 다른 A2A client가 HTTPS 주소로 연결하고, 로컬 gateway가 에이전트별 endpoint와 bearer token을 제공한다고 설명한다. 현재 README 기준 Claude Code만 기본 활성이고 Cursor, Codex, Oh My Pi, GitHub Copilot CLI는 시험용 scaffold이며 기본 비활성이다. 이 Topic은 제품 개요와 소스 조사, 설치, 실행, Gobi 앱 연결, 안전한 작업 위임을 이론과 실습으로 번갈아 익힌다.

### 학습 목표

- 제품 목적과 구성요소 사이의 요청 흐름을 설명한다.
- 저장소의 핵심 파일을 읽고 각 책임을 요약한다.
- Windows에서 저장소 기반 설치와 실행을 검증한다.
- Gobi 앱에 Claude Code remote worker를 추가하고 격리된 테스트 작업을 위임한다.
- 학습 산출물과 영상 제작용 장면 순서·캡처 목록을 만든다.

### 학습 대상과 산출물 수준

실습 문서는 IT 경험 유무와 관계없이 AI로 무언가를 만들어 보고 싶은 빌더스라운지 멤버가 대상이다. Windows 화면에서 어디를 열고 무엇을 입력하는지, 어떤 결과가 나오면 성공인지, 막히면 무엇을 확인하는지 단계별로 적는다. 코드와 프로토콜의 세부 설명은 더 알아보고 싶은 멤버를 위한 참고로 둔다.

영상은 빌더스라운지 밖의 유튜브 시청자도 대상으로 한다. Gobi나 A2A를 처음 듣는 시청자에게 먼저 쓰임을 설명하고, 같은 샘플 파일의 요청과 결과를 보여 준다. 기술 용어는 처음 나올 때 쉬운 말로 풀이하고 화면에서 봐야 할 부분을 자막이나 확대 화면으로 짚는다.

| 모듈 | 산출물과 설명에 적용할 기준 |
|---|---|
| M1 제품 이해 | “Gobi 앱에서 Windows PC의 AI에게 샘플 파일 요약을 맡긴다”부터 보여 준다. 연결 그림은 Gobi 앱, 연결 통로, 내 PC 세 부분으로 소개하고 각 기술 이름은 그 역할을 설명한 뒤 붙인다. |
| M2 Windows 설치 | PowerShell 여는 법부터 안내한다. 각 단계에 복사할 명령, 입력 위치, 예상 결과, 계속 진행할 수 있는 조건을 적는다. |
| M3 소스 읽기 | 한 요청을 따라가며 받는 곳, 권한을 확인하는 곳, 실제로 일하는 곳을 보여 준다. 파일·함수와 프로토콜 근거는 선택해서 볼 수 있는 참고로 제공한다. |
| M4 첫 작업 위임 | 공유 가능한 데모 폴더와 샘플 파일, 그대로 쓸 요청 문장, 결과 확인 방법을 제공한다. 연결이 막힌 경우 확인할 화면도 함께 보여 준다. |
| M5 문서와 영상 | 문서는 시작부터 첫 성공까지 읽는 순서로, 영상은 사용 장면 → 연결 그림 → 데모 요청과 결과 → 따라 할 자료 순으로 구성한다. |

### 기간 적정성 검토

**사용자 확정 기간**: 1주 (오늘 방송 실험을 시작하고, 12월 6일까지 문서와 영상 제작 자료 정리)
**복잡도**: 중간 — Python 도구, local server, 공개 HTTPS tunnel, bearer token, remote agent, A2A task lifecycle이 결합된다.
**기간 평가**: Claude Code 한 종류로 연결해 샘플 작업을 맡기는 범위에는 1주가 적절하다. 첫 2시간은 제품 이해, Windows 설치, 핵심 코드 조사와 첫 연결 시도에 쓰고, 남은 실습과 문서·영상 자료 정리는 후속 세션에 배정한다.
**결정**: 사용자가 1주 일정을 확인했으므로 해당 범위로 진행한다. 매일 가용 시간은 Daily Learning에서 확인하고 20% 버퍼를 둔다.

## 학습 방식과 일정

설치 전에 README와 A2A의 역할, 연결 구조, 비밀값 취급을 먼저 학습한다. 이후 제품을 설치해 현재 PC 환경에서 어떤 파일과 명령을 쓰는지 확인한다. 설치된 버전과 공식 저장소 코드를 기준으로 `main.py`, `config.py`, `gateway.py`, `auth.py`, `service.py`, `agents/claude.py`를 조사하고, 조사한 각 흐름을 실행 결과와 대조한다. 이론은 약 25%, 직접 확인·설치·실행·위임·정리는 약 75%로 배분한다.

| 날짜 | 학습 초점 | 완료 증거 |
|---|---|---|
| 11/29 (방송) | 제품 개요와 A2A 흐름 파악, 환경 사전 점검, 설치, 코드 구조 1차 확인, 첫 실행·위임은 안전 조건 충족 시 진행 | WorkLog, 설치/실행 기록, 캡처 목록, 방송 중 확인된 결과 |
| 11/30–12/02 | 코드·설정·인증·터널 흐름을 실행 결과와 교차 확인, 누락된 실습 보완 | 출처가 달린 개념/운영 노트, 문제 해결 기록 |
| 12/03–12/05 | 재현 가능한 Windows 안내와 테스트 시나리오 작성, 영상 장면/내레이션 구성 | 학습 가이드 초안, 장면표, 안전 검토된 캡처 |
| 12/06 | 산출물 정리, 사실·링크·화면 보안 점검, 회고와 다음 영상 제작 준비 | 완료된 문서, Topic Retrospective, 다음 단계 |

세션별 시간은 고정하지 않는다. 각 Daily Learning에서 사용 가능한 시간을 확인해 핵심 작업부터 정하고, 추정 시간의 20%를 버퍼로 둔다.

### 첫 방송 세션의 범위

| 구간 | 모듈 | 범위와 완료 증거 | 영상 캡처 |
|---|---|---|---|
| 0–12분 | M1 | 샘플 파일 요약 사례로 쓰임을 소개하고 README로 앱에서 PC까지의 흐름을 설명한다. | 쉬운 연결 그림과 공식 README |
| 12–32분 | M2 | Windows에서 설치를 준비하고 저장소와 설치 버전을 확인한다. | 비밀값이 없는 설치 결과 |
| 32–54분 | M3 | 설치한 코드에서 gateway·인증·Claude 실행 지점을 찾아 로컬 응답과 대조한다. | 코드와 로컬 실행 결과 |
| 54–84분 | M4 | 로컬 실행이 확인되면 Gobi 앱에서 별도 데모 폴더의 샘플 파일 요약을 맡긴다. | 앱의 요청과 응답 |
| 84–96분 | M1–M4 | 관찰 결과, 막힌 점, 개선 제안과 캡처 위치를 WorkLog에 남긴다. | 다시 쓸 장면 표시 |
| 96–120분 | 여유 시간 | 설치나 연결이 지연되면 이 시간을 먼저 쓰고, 해결하지 못한 단계는 후속 세션으로 넘긴다. | 재현에 필요한 오류 화면 |

첫 세션은 120분이며 24분을 여유 시간으로 둔다. 각 모듈의 전체 시간은 일주일 기준이다. 영상 캡처 시점에는 아래 캡처 기준을 적용한다.

## 전체 모듈 개요

| 모듈 | 제목 | 난이도 | 예상 시간 | 핵심 결과 |
|---|---|---:|---:|---|
| M1 | 제품 이해와 안전한 실험 설계 | ⭐ | 1.0h | 제품 설명, 아키텍처 스케치, 환경 점검표 |
| M2 | Windows 설치와 코드 지형도 | ⭐⭐ | 1.5h | 설치 기록, 저장소 파일 지도 |
| M3 | 설정·gateway·인증 코드 읽기 | ⭐⭐ | 1.5h | 코드 근거 노트, 실행 경로 설명 |
| M4 | 터널 연결과 Gobi worker 실습 | ⭐⭐⭐ | 2.0h | 안전한 remote task 위임 증거, 문제 해결 기록 |
| M5 | 학습 문서와 영상 제작 패키지 | ⭐⭐ | 2.0h | 재현 안내, 장면표, 캡처 체크리스트, 회고 |

**합계**: 약 8시간 (모듈별 여유 시간 포함). 첫 방송의 2시간도 이 추정에 포함한다.

## M1 — 제품 이해와 안전한 실험 설계

**난이도**: ⭐  
**예상 시간**: 1.0h  
**산출물 폴더**: `01-Product-Overview/`

### 학습 목표
- [ ] gobi-a2a가 해결하는 문제를 자신의 말로 설명한다.
- [ ] Gobi app → Gobi harness → HTTPS tunnel → local gateway → agent 요청 흐름을 설명한다.
- [ ] A2A Agent Card, SendMessage, GetTask, CancelTask와 bearer token을 개략적으로 구분한다.
- [ ] 안전하게 캡처할 정보와 프레임에서 제외할 정보를 구분한다.

### 주요 개념
1. **A2A gateway**: agent를 A2A 요청으로 호출할 수 있게 하는 중간 서비스다. 이 제품은 로컬 agent CLI/SDK를 endpoint에 연결한다.
2. **Agent Card**: README가 설명하는 공개 capability 문서이며 harness가 `/.well-known/agent-card.json`에서 읽는다.
3. **Task lifecycle**: README는 SendMessage로 작업을 보내고 GetTask로 조회하며 CancelTask로 중단한다고 설명한다.
4. **Tunnel과 bearer token**: public HTTPS 주소는 앱에서 접근할 경로이고 token은 호출 권한을 보호한다. 둘 모두 화면과 공개 산출물에서 숨긴다.
5. **현재 지원 상태**: 저장소 README에서 Claude Code는 기본 활성, 다른 네 agent는 scaffold/기본 비활성으로 표시된다. 실제 환경 상태는 설치 시 재확인한다.

### 실습 과제

**실습 1: 저장소 첫 화면에서 제품 설명 찾기** ⭐  
- **목적**: 설치 전에 제품이 무엇을 제공하는지 원문으로 확인한다.
- **단계**: 공식 README의 첫 설명, supported agents 표, architecture를 읽고 기능과 미지원 상태를 각각 메모한다.
- **예상 시간**: 15분
- **검증**: 요약의 각 사실에 README URL/섹션을 붙인다.

**실습 2: 시스템 흐름을 손으로 정리하기** ⭐  
- **목적**: 설치 후 무엇을 검증할지 기준을 만든다.
- **단계**: Gobi 앱부터 Claude Code까지 구성요소를 순서대로 적고 각 구간의 역할과 확인 가능한 관찰값을 적는다.
- **예상 시간**: 20분
- **검증**: Agent URL, Agent Card, task 상태, 실제 agent 결과를 서로 혼동하지 않고 말할 수 있다.

**실습 3: 캡처 안전 구역 정하기** ⭐  
- **목적**: 라이브와 추후 영상에서 비밀정보 노출을 막는다.
- **단계**: 안전한 테스트 폴더와 화면 구도를 정하고 토큰·터널 주소·개인 경로가 프레임에 들어가지 않는지 확인한다.
- **예상 시간**: 10분
- **검증**: 공개 가능한 캡처 목록과 캡처 금지 화면 목록이 구분돼 있다.

### 산출물
`01-Product-Overview/README.md`, `concepts/request-flow.md`, `guides/safe-capture-checklist.md`. 실제 문서를 만들 때 README에는 학습 순서, 각 문서 링크와 한 줄 설명을 넣는다.

### Definition of Done
- [ ] 제품 목적과 범위를 공식 README 근거로 설명한다.
- [ ] 아키텍처 흐름을 단계별로 설명한다.
- [ ] 현재 기본 활성/비활성 agent 상태를 구분한다.
- [ ] 캡처 가능한 화면과 금지 화면을 정한다.
- [ ] WorkLog와 Daily Retrospective를 기록한다.

### Self-Assessment
- [ ] 이 시스템에서 Gobi 앱과 내 PC 사이에 어떤 구성요소가 있는가?
- [ ] public HTTPS 주소와 bearer token은 각각 무엇을 하는가?
- [ ] 코드가 조사되지 않은 사실과 README에서 확인된 사실을 구분할 수 있는가?

### 시간 배분
- 개념 학습: 12분
- README 확인과 흐름 정리: 20분
- 캡처 설계: 10분
- WorkLog: 6분
- 여유 시간: 12분
- **합계**: 약 1시간 (20% 버퍼 포함)

### 참조 자료
- [공식 README — Architecture / Supported agents](https://github.com/gobi-ai/gobi-a2a) — 제품 설명과 구성 흐름
- [A2A Protocol](https://a2a-protocol.org/) — 용어 확인; 세부 지원 동작은 저장소 구현과 대조

## M2 — Windows 설치와 코드 지형도

**난이도**: ⭐⭐  
**예상 시간**: 1.5h  
**산출물 폴더**: `02-Windows-Setup/`

### 학습 목표
- [ ] README의 macOS Quick Start와 any-OS clone 절차의 차이를 설명한다.
- [ ] Python, uv, Git, Claude Code와 tunnel 준비 상태를 확인한다.
- [ ] 프로젝트를 격리된 위치에 clone하고 의존성을 설치하거나, 설치 전제조건이 막히면 재현 가능한 blocker 기록을 남긴다.
- [ ] 설치 결과의 버전/경로를 비밀값 없이 기록한다.

### 주요 개념
1. **uv tool install과 clone 기반 개발 실행**: README의 간편 시작은 Mac 중심이고, 수동 clone 절차는 모든 OS를 대상으로 한다.
2. **가상환경**: clone 절차는 `uv sync`로 프로젝트 환경을 맞춘다.
3. **설정 파일**: `a2a.example.yaml`을 바탕으로 `a2a.yaml`을 구성한다. 실행 전 예제와 현재 config schema를 확인한다.
4. **OS별 자동화 차이**: README가 안내하는 `service.py`의 background/LaunchAgent 흐름은 macOS에 맞춘 부분이 있으므로 Windows 동작을 같은 것으로 가정하지 않는다.

### 실습 과제

**실습 1: 사전 조건 확인** ⭐  
- **목적**: 변경 작업 전에 현재 환경과 부족한 요소를 기록한다.
- **단계**: PowerShell에서 Git/Python/uv/Claude Code/tunnel의 버전 및 로그인 상태를 확인하고, 설치할 도구만 목록화한다. 기존 도구를 무조건 업그레이드하지 않는다.
- **예상 시간**: 20분
- **검증**: WorkLog에 확인 결과와 미설치 항목이 정리돼 있다.

**실습 2: 격리된 저장소 설치** ⭐⭐  
- **목적**: 소스와 환경을 분리해 설치 경로를 재현한다.
- **단계**: 사용자가 검토한 작업 경로에 공식 저장소를 clone하고 `uv sync` 또는 저장소의 현재 Windows 안내를 따른다. secret을 출력하거나 파일에 기록하지 않는다.
- **예상 시간**: 35분
- **검증**: CLI 실행/도움말 또는 의존성 설치 상태를 확인하고 commit/설치 버전을 기록한다.

**실습 3: 코드 지형도 만들기** ⭐  
- **목적**: 소스 분석 순서를 준비한다.
- **단계**: README가 지목하는 `main.py`, `config.py`, `service.py`, `gateway.py`, `auth.py`, `agents/claude.py`, `agents/cli.py`, `tests/`, `docs/`의 위치와 예상 책임을 적는다.
- **예상 시간**: 15분
- **검증**: 각 경로가 저장소에 존재하는지 확인하고 예상과 확인 사실을 표시한다.

### 산출물
`02-Windows-Setup/README.md`, `guides/windows-install.md`, `guides/environment-check.md`, `concepts/repository-map.md`.

### Definition of Done
- [ ] 사용 중인 OS와 도구 버전을 기록한다.
- [ ] Mac Quick Start와 Windows 수동 설치 경로를 구분한다.
- [ ] 설치 성공 또는 구체적 blocker를 증거와 함께 기록한다.
- [ ] 실행에 필요한 `a2a.yaml`의 출처와 위치를 확인한다.
- [ ] 코드 지형도를 만든다.
- [ ] 캡처에 개인 경로·토큰·터널 주소가 없는지 확인한다.
- [ ] WorkLog와 Daily Retrospective를 기록한다.

### Self-Assessment
- [ ] README의 두 실행 경로가 왜 다르게 안내되는지 설명할 수 있는가?
- [ ] Python/uv 설치 실패와 앱 연결 실패를 구분해 조사할 수 있는가?
- [ ] 실행 전제조건을 버전과 명령 결과로 기록할 수 있는가?

### 시간 배분
- 개념 학습: 16분
- 사전 점검과 설치: 37분
- 코드 지형도와 기록: 19분
- 여유 시간: 18분
- **합계**: 약 1.5시간 (20% 버퍼 포함)

### 참조 자료
- [공식 README — Quick Start / By hand, from a clone](https://github.com/gobi-ai/gobi-a2a) — Windows 실습 경로 설계
- [공식 저장소 파일 목록](https://github.com/gobi-ai/gobi-a2a/tree/main) — 현재 코드와 설정 위치 확인

## M3 — 설정·gateway·인증 코드 읽기

**난이도**: ⭐⭐  
**예상 시간**: 1.5h  
**산출물 폴더**: `03-Code-Walkthrough/`

### 학습 목표
- [ ] 실행 진입점에서 설정 로딩과 gateway 생성까지의 경로를 코드 근거로 추적한다.
- [ ] FastAPI gateway, agent mount, auth middleware의 책임을 설명한다.
- [ ] Claude Agent SDK 실행과 task 상태 확인의 연결을 찾아 README 설명과 대조한다.
- [ ] Windows에서 서비스를 시작하는 명령과 macOS 전용 자동 시작 동작을 구분한다.

### 주요 개념
1. **CLI entry point**: `main.py`가 command 실행을 연결한다는 저장소 README 설명을 실제 코드와 대조한다.
2. **Configuration validation**: `config.py`와 sample YAML에서 필수/선택 설정 및 agent enablement를 추적한다.
3. **Gateway and middleware**: `gateway.py`의 route mount와 `auth.py`의 bearer token 보호 지점을 본다.
4. **Agent executor**: `agents/claude.py`와 공통 실행 코드가 agent 요청을 어떻게 수행하는지 확인한다.
5. **Windows 운영 경계**: `service.py`가 제공하는 기능 중 OS 의존 부분을 구분하고, 수동 foreground 실행을 우선 검토한다.

### 실습 과제

**실습 1: 요청 흐름을 코드로 추적** ⭐⭐  
- **목적**: 제품 설명을 파일 단위 구현으로 연결한다.
- **단계**: README의 코드 지도에서 출발해 main → config → gateway → agent mount 흐름을 따라가며 함수/클래스 이름과 파일 경로를 적는다.
- **예상 시간**: 25분
- **검증**: 각 설명은 실제 코드 위치에 연결되고, 추론은 추론이라고 표시한다.

**실습 2: 인증 경계와 로그 확인** ⭐⭐  
- **목적**: 공유 화면과 운영에서 유출될 수 있는 민감 정보를 파악한다.
- **단계**: auth middleware와 시작 로그에서 token/address 처리 방식을 확인한다. token 값을 직접 복사하거나 출력하지 않고, 필요한 경우 캡처를 중단한다.
- **예상 시간**: 20분
- **검증**: 인증이 적용되는 범위와 화면에서 가릴 항목을 적는다.

**실습 3: 코드 설명을 작은 실험으로 검증** ⭐⭐  
- **목적**: 코드에서 읽은 설정 효과를 안전한 테스트 config로 확인한다.
- **단계**: 현재 config의 agent enablement와 port 값을 확인하고 README의 실행 설명과 대조한다. 실제 공개 시작은 M4에서 한다.
- **예상 시간**: 20분
- **검증**: 코드 근거와 로컬 관찰 결과가 일치하거나 차이가 기록돼 있다.

### 산출물
`03-Code-Walkthrough/README.md`, `concepts/request-lifecycle.md`, `concepts/auth-and-config.md`, `guides/windows-run-path.md`.

### Definition of Done
- [ ] 주요 파일의 역할을 소스 근거로 기록한다.
- [ ] 설정부터 agent 실행까지 데이터 흐름을 설명한다.
- [ ] A2A task 흐름과 agent 내부 실행을 구분한다.
- [ ] token/address 처리의 화면 보안 기준을 확인한다.
- [ ] Windows 수동 실행과 macOS 자동시작을 구분한다.
- [ ] WorkLog와 Daily Retrospective를 기록한다.

### Self-Assessment
- [ ] 새 agent endpoint가 어떤 경로로 gateway에 등록되는지 설명할 수 있는가?
- [ ] 잘못된 token이나 설정 문제를 어디서부터 확인할지 설명할 수 있는가?
- [ ] README 설명과 실제 코드가 다르면 차이를 근거로 기록할 수 있는가?

### 시간 배분
- 개념 학습: 16분
- 소스 추적과 실습: 46분
- 코드 근거와 WorkLog: 10분
- 여유 시간: 18분
- **합계**: 약 1.5시간 (20% 버퍼 포함)

### 참조 자료
- [공식 저장소 코드](https://github.com/gobi-ai/gobi-a2a/tree/main/gobi_a2a) — 실행 진입점·gateway·인증·agent 구현
- [공식 저장소 docs](https://github.com/gobi-ai/gobi-a2a/tree/main/docs) — 설정과 protocol 설명

## M4 — 터널 연결과 Gobi worker 실습

**난이도**: ⭐⭐⭐  
**예상 시간**: 2.0h  
**산출물 폴더**: `04-Remote-Agent-Lab/`

### 학습 목표
- [ ] 선택한 tunnel이 Gobi가 요구하는 public HTTPS 주소를 제공하는지 확인한다.
- [ ] token을 안전하게 설정하고 화면/채팅/로그/산출물에 노출하지 않는다.
- [ ] Remote agent worker를 Gobi Personal agent에 등록한다.
- [ ] 격리된 테스트 폴더에서 최소 권한의 작업을 위임하고 결과를 확인한다.
- [ ] 실패 시 endpoint, Agent Card, auth, process, tunnel 순서로 구분해 진단한다.

### 주요 개념
1. **Public HTTPS requirement**: README는 Gobi가 public `https://` 주소만 호출한다고 설명한다.
2. **Tunnel choice**: README 기준 Tailscale Funnel 주소는 고정되고 Cloudflare Quick Tunnel은 매 시작마다 바뀐다. 현재 가용성과 선택은 실습 전에 점검한다.
3. **Remote worker registration**: endpoint 주소와 token을 Gobi 앱의 worker 설정에 등록한다.
4. **Least-risk task**: 첫 위임은 개인/중요 저장소가 아닌 별도 테스트 폴더에서 읽기 중심 또는 작은 명시적 변경으로 한다.
5. **Polling/task state**: README 기준 harness가 SendMessage를 보내고 GetTask로 상태를 확인한다. 실측 동작은 오늘 연결 결과와 함께 기록한다.

### 실습 과제

**실습 1: 로컬 endpoint 확인** ⭐  
- **목적**: 외부 공개 전에 gateway 자체가 준비됐는지 확인한다.
- **단계**: 공식 Windows 실행 절차와 현재 source/config를 기준으로 server를 시작하고 localhost 상태/Agent Card를 점검한다. token 값을 화면에 남기지 않는다.
- **예상 시간**: 25분
- **검증**: server 시작과 endpoint 응답을 비밀값 없는 로그/메모로 확인한다.

**실습 2: HTTPS tunnel과 Gobi 연결** ⭐⭐⭐  
- **목적**: 로컬 agent를 앱에서 호출할 수 있는 경로를 만든다.
- **단계**: tunnel 선택 근거를 기록하고, 필요 시 방송 화면을 멈추거나 비공개 화면으로 전환해 비밀값을 설정한다. Gobi app에서 Remote agent를 추가하고 lookup 상태를 확인한다.
- **예상 시간**: 35분
- **검증**: worker가 앱에서 사용 가능한 상태이며 token/address는 캡처·WorkLog에 없다.

**실습 3: 격리 폴더에 안전한 작업 위임** ⭐⭐  
- **목적**: 요청부터 agent 결과까지 end-to-end를 확인한다.
- **단계**: 임시 테스트 폴더에 파일 목록/간단한 설명 요청 또는 명시적으로 승인된 작은 파일 작업을 맡긴다. 변경이 있으면 diff를 검토한다.
- **예상 시간**: 25분
- **검증**: 요청, task 완료 상태, agent 결과, 변경 여부를 서로 대조한다.

### 산출물
`04-Remote-Agent-Lab/README.md`, `guides/remote-worker-setup.md`, `troubleshooting/first-connection.md`, `examples/safe-delegation-task.md`. 실제 secret은 문서와 config 예시에서 제거한다.

### Definition of Done
- [ ] local server와 A2A endpoint 확인 결과를 기록한다.
- [ ] tunnel 선택과 연결 조건을 기록한다.
- [ ] Gobi 앱에서 Remote agent worker를 등록한다.
- [ ] 테스트 폴더에서 실제 작업을 위임하고 결과를 검토한다.
- [ ] 실패한 경우 증상·원인·해결 또는 미해결 상태를 기록한다.
- [ ] 캡처를 검토해 token, 주소, 개인 정보가 없는지 확인한다.
- [ ] WorkLog와 Daily Retrospective를 기록한다.

### Self-Assessment
- [ ] local gateway와 public tunnel의 역할을 설명할 수 있는가?
- [ ] worker가 조회되지 않을 때 endpoint, HTTPS, Agent Card, token을 구분해 확인할 수 있는가?
- [ ] 원격 agent에 맡길 작업 범위를 안전하게 제한할 수 있는가?

### 시간 배분
- 개념 학습: 22분
- endpoint와 터널 실습: 45분
- 작업 위임과 결과 검토: 22분
- WorkLog: 7분
- 여유 시간: 24분
- **합계**: 약 2시간 (20% 버퍼 포함)

### 참조 자료
- [공식 README — Connecting to Gobi / Quick Start](https://github.com/gobi-ai/gobi-a2a) — endpoint, token, tunnel 안내
- [공식 Troubleshooting docs](https://github.com/gobi-ai/gobi-a2a/tree/main/docs) — 연결 문제와 복구 항목 확인

## M5 — 학습 문서와 영상 제작 패키지

**난이도**: ⭐⭐  
**예상 시간**: 2.0h  
**산출물 폴더**: `05-Learning-Video-Kit/`

### 학습 목표
- [ ] 실습한 순서대로 다른 사람이 재현할 수 있는 Windows 가이드를 완성한다.
- [ ] 계획, 직접 관찰, 공식 저장소 주장, 미확인 내용을 분리해서 기록한다.
- [ ] 영상용 장면 순서, 설명 포인트, 보안 검토된 캡처 목록을 만든다.
- [ ] 다음 단계로 남길 영상 편집/추가 검증 항목을 명확히 적는다.

### 주요 개념
1. **Evidence-based learning artifact**: 직접 확인하지 않은 단계를 성공으로 표시하지 않는다.
2. **Capture plan**: 각 캡처는 영상에서 전달할 한 가지 학습 포인트와 연결한다.
3. **Secret-safe media**: 토큰, 외부 접근 주소, 계정 정보, 개인 경로를 프레임에서 제외한다.
4. **Reusable guide**: 버전, OS, 명령, 예상 결과, 실패 시 확인 순서를 기록한다.

### 실습 과제

**실습 1: 재현 가능한 학습 문서 작성** ⭐⭐  
- **목적**: 실제 학습 결과를 교과서 품질의 문서로 남긴다.
- **단계**: 설치 경로, 환경 전제, 실행, 연결, 작업 위임, 문제 해결을 실제 관찰만으로 작성한다. 공식 설명에는 출처 링크를 붙인다.
- **예상 시간**: 35분
- **검증**: 절차마다 사전 조건과 성공 확인 방법이 있다.

**실습 2: 영상 장면표 작성** ⭐  
- **목적**: 후속 영상 제작에서 빠뜨릴 설명과 화면을 줄인다.
- **단계**: 오프닝 질문 → 제품 개요 → 코드 흐름 → 설치 → 연결 → 실제 위임 → 배운 점 순으로 장면, 내레이션 요점, 필요한 캡처를 정한다.
- **예상 시간**: 25분
- **검증**: 각 장면에 학습 목표와 화면 자료가 연결돼 있다.

**실습 3: 최종 캡처 검토와 회고** ⭐⭐  
- **목적**: 공개 영상으로 옮길 수 있는 자료만 선별한다.
- **단계**: 모든 캡처를 다시 보고 token, tunnel URL, 계정, 개인 경로, 민감한 파일 내용을 가린다. 캡처가 없는 결과는 억지로 성공으로 묘사하지 않는다.
- **예상 시간**: 20분
- **검증**: 공개 가능/재촬영 필요/사용 금지로 분류하고 Daily 및 Topic Retrospective를 작성한다.

### 산출물
`05-Learning-Video-Kit/README.md`, `guides/windows-reproduction.md`, `video/scene-outline.md`, `video/capture-checklist.md`, `troubleshooting/known-issues.md`.

### Definition of Done
- [ ] Windows 재현 가이드가 실제 검증 상태와 일치한다. IT 경험이 없는 멤버 기준으로 문서를 처음부터 따라 읽으며 누락된 화면, 명령 입력 위치, 성공 표시, 실패 시 첫 확인 항목을 점검한다.
- [ ] 코드 설명과 제품 동작에 공식 출처/파일 근거가 있다.
- [ ] 실패·미확인 항목이 성공으로 포장되지 않았다.
- [ ] 영상 장면표와 캡처 목록에 개념 설명, 요청 문장, 결과가 연결되어 있다. Gobi를 처음 보는 시청자가 도구의 쓰임과 데모 결과를 이해할 수 있는지 점검한다.
- [ ] 공개 불가 정보를 담은 캡처가 제외되거나 안전하게 재촬영됐다.
- [ ] WorkLog와 Daily Retrospective가 완료됐다.
- [ ] Topic Retrospective와 다음 영상 단계가 기록됐다.

### Self-Assessment
- [ ] 처음 보는 사람이 문서와 출처만으로 핵심 절차를 따라갈 수 있는가?
- [ ] 계획, 관찰, 저장소 문서, 추론을 구분했는가?
- [ ] 영상 자료에 비밀정보가 없는지 확인했는가?

### 시간 배분
- 문서 구성과 증거 검토: 22분
- 재현 가이드와 영상 장면표 작성: 54분
- 캡처 검토와 회고: 20분
- 여유 시간: 24분
- **합계**: 약 2시간 (20% 버퍼 포함)

### 참조 자료
- [공식 README](https://github.com/gobi-ai/gobi-a2a) — 문서와 영상에서 제품 사실 검증
- 이전 모듈의 WorkLog와 실제 캡처 — 현장 실습 증거; 자격 증명은 포함하지 않음

## 캡처 계획 및 보안 기준

캡처는 영상 증거를 위한 학습 산출물이다. 캡처 기능은 사용자가 조작하는 앱에서 적절한 도구로 수행하고, 각 캡처의 날짜·장면 번호·설명만 WorkLog에 적는다.

| 시점 | 필요한 화면 | 영상에서 보여 줄 내용 | 공개 전 기준 |
|---|---|---|---|
| M1 | 공식 저장소 README와 architecture 섹션 | 제품의 역할과 요청 흐름 | 계정 정보가 있는 브라우저 chrome 제외 |
| M2 | 저장소 파일 구조와 설치 결과 | Windows에서 설치 준비/코드 위치 | 사용자명·개인 경로·환경변수 값 제거 |
| M3 | 핵심 소스 파일의 관련 코드 부분 | gateway/auth/agent 흐름 | token 상수·실제 URL·비밀 config 배제 |
| M4 | server 실행 성공 및 Gobi worker 화면 | 로컬 agent 연결과 실제 작업 | **token과 tunnel address가 보이는 terminal/app 화면은 촬영 금지**; 입력 단계 캡처 중지 |
| M4 | 테스트 작업 요청과 안전한 결과 | 실제 위임의 end-to-end | 테스트 폴더만 사용, 파일 내용·계정 식별자 검토 |
| M5 | 산출물 목차와 장면표 | 배운 내용의 재사용/영상화 | 내부 경로와 다른 개인 자료 배제 |

## WorkLog 작성 가이드

각 학습 세션마다 `vl_worklog/YYYYMMDD_M{X}_GOBI-A2A.md`를 작성한다. 오늘 방송 기록은 계획과 실제 진행, 사용자 직접 보고, 도구로 확인한 결과를 구분하고, 설치/실행이 안 된 단계는 실패 또는 미확인으로 남긴다.

필수 항목: 오늘의 목표, 진행 내용과 실제 명령/결과, 코드/공식 문서 근거, 문제 해결 로그, 캡처 파일 또는 캡처 미실시 이유, DoD 상태, Daily Retrospective, 다음 세션 준비.

## Retrospective 가이드

### Daily Retrospective (매일 5–10분)
- What went well? 무엇을 직접 확인했는가?
- What could improve? 막힌 점과 계획 대비 차이는 무엇인가?
- Insights: 제품/프로토콜에 대해 오늘 배운 것은 무엇인가?
- Tomorrow's focus: 가장 중요한 다음 실습은 무엇인가?

### Module Retrospective (모듈 완료 시 15–20분)
- 계획과 실제의 차이, 목표 달성도, 코드/운영 설명의 정확성, 캡처 품질, 다음 모듈 조정을 기록한다.

### Topic Retrospective (기간 종료 시 30–60분)
- 학습 목표 달성도, 재현성, VibeLearn 공부+실습 균형, 문서/영상 자료 품질, 미해결 문제와 후속 영상 제작 단계를 정리한다.

## 산출물 구조

Topic은 `topic_starter.md`와 `topic_info.md`, `vl_prompts/`, `vl_roadmap/`, `vl_worklog/`, `vl_materials/`를 사용한다. 각 모듈의 산출물은 위에 지정한 `01-Product-Overview/`부터 `05-Learning-Video-Kit/`까지의 폴더에 정리한다. 마지막 모듈을 마치면 Topic 최상위 README에 학습 순서와 결과를 연결한다.

## 진행 상황 추적

| 모듈 | 시작일 | 종료일 | 상태 | DoD 달성률 | 비고 |
|---|---|---|---|---|---|
| M1 | 2026-11-29 | | 일부 수행 | — | 제품 소개, 비교표, 연결 흐름도 작성 |
| M2 | 2026-11-29 | | 일부 수행 | — | Windows 설치 및 버전 확인. 재현 안내 보완 예정 |
| M3 | 2026-11-29 | | 일부 수행 | — | 핵심 코드 역할과 로컬 응답 확인 |
| M4 | 2026-11-29 | | 보류 | — | iPhone 상단에 Personal agent가 보이지 않음. 메뉴 경로 또는 앱 버전 확인 후 Remote agent 등록부터 재개 |
| M5 | | | ⏳ | 0% | 학습 문서와 영상 제작 자료. 목표일은 12월 6일 |

[[20261129_M1_GOBI-A2A#iPhone 앱에서 막힌 지점|첫 세션의 문제와 재개 조건]]

## 전체 성공 기준

- [ ] 5개 모듈의 DoD를 실제 증거에 맞게 갱신한다.
- [ ] Windows에서 설치/실행을 검증하거나 막힌 원인을 재현 가능하게 기록한다.
- [ ] Gobi 앱에서 안전한 테스트 작업을 위임하거나, 불가 사유를 공식 문서 및 관찰에 근거해 남긴다.
- [ ] 최소 5개 모듈 산출물 폴더를 내용이 있을 때 생성하고 각 README 링크를 검증한다.
- [ ] WorkLog 및 Topic Retrospective를 완성한다.
- [ ] 영상 장면표와 공개 가능한 캡처 자료를 준비한다.
- [ ] token, tunnel URL, 계정 정보가 캡처/문서/영상에 노출되지 않는다.
- [ ] Self-Assessment에서 제품 흐름, 운영 방법, 문제 진단을 설명할 수 있다.

## 연구 근거 및 이번 학습에 반영한 내용

- [[Roundup/2026-11-22 - Live38 Weekly Rundown#1부: 첫 번째 실험|방송 커버리지]]: 오늘 방송에서 gobi-a2a의 구조 분석·실사용·피드백을 진행하고, 첫 설치·실행을 다룬다는 커버리지에 맞췄다.
- [gobi-a2a README](https://github.com/gobi-ai/gobi-a2a): Mac 중심의 Quick Start와 any-OS 수동 clone 경로가 구분돼 있어 Windows 실습을 clone 방식으로 계획했다. 소스 분석 파일은 README의 코드 지도에 따라 골랐다.
- 사용자 요청: 제품을 먼저 이해하고 설치한 뒤 소스 조사와 실습을 병행하고, 영상 제작을 위한 캡처를 남기도록 학습 흐름을 구성했다.
- 조정/제외: 1주 안에 모든 agent 구현·배포를 다루지 않고 Claude Code의 기본 경로를 우선한다. 저장소 README가 다른 agent를 scaffold로 표시하기 때문이다. 화면 캡처는 토큰이나 공개 주소 노출 위험 때문에 제한한다.

## 품질 체크

- [x] 5개 모듈, 점진적 난이도, Capstone 성격의 M5 포함
- [x] 각 모듈에 목표·개념·실습·산출물·DoD·자가평가·시간·참조 포함
- [x] 실습 비중 우선, Windows 환경 고려, 20% 버퍼 포함
- [x] WorkLog 및 Daily/Module/Topic Retrospective 안내
- [x] 영상용 캡처 시점과 비밀정보 금지 기준 포함
- [x] 첫 세션 관찰 결과에 따라 M1–M4 상태와 날짜 갱신
