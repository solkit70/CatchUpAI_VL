# VibeLearn AI Topic Starter

> 이 파일은 새로운 Topic 학습을 시작할 때 작성하는 템플릿입니다.
>
> **사용 방법**:
> 1. 이 파일을 복사하여 `[TopicName]_topic_starter.md`로 저장
> 2. 아래 항목들을 채워서 작성
> 3. AI에게 이 파일을 전달하여 Topic 폴더 구조 생성 요청
> 4. 생성된 폴더에서 학습 시작!

---

## 📌 Topic 기본 정보

### Topic 이름
**형식**: 영문, 하이픈 또는 언더스코어 사용 (공백 없음)
**예시**: `MCP-Basics`, `Docker_Fundamentals`, `FastAPI-Tutorial`

```
Topic 이름: GOBI-A2A
```

### Topic 설명
**목적**: 이 Topic이 무엇인지 한두 문장으로 설명

```
설명: gobi-a2a가 Windows PC의 코딩 에이전트를 Gobi 앱과 연결하는 구조를 배우고, 설치와 소스 조사 후 앱에서 실제 작업을 맡겨 본다.
```

### 학습 목적
**왜 이것을 배우는가?**

```
학습 목적:
- 제품의 용도와 요청 흐름을 설명한다.
- Windows에서 설치한 버전의 소스와 실행 절차를 조사하고, 읽은 내용을 작은 실습으로 확인한다.
- 다른 학습자가 따라 할 문서와 후속 영상에 쓸 화면 캡처를 남긴다.
```

### 예상 학습 기간
**현실적으로 예상되는 기간**

```
예상 기간: 1주 (2026-11-29 방송에서 첫 세션 2시간, 2026-12-06까지 문서와 영상 제작 자료 정리)
```

---

## 🎯 학습 목표

**이 Topic을 완료했을 때 달성하고 싶은 구체적 목표**

```
- [ ] Gobi 앱에서 로컬 Claude Code까지 요청이 전달되는 과정을 설명할 수 있다.
- [ ] Windows에서 설치한 버전을 기록하고 gateway, 인증, Claude 실행 코드의 역할을 찾아 설명할 수 있다.
- [ ] Gobi 앱에서 별도 데모 폴더의 샘플 작업을 위임하고 결과를 확인할 수 있다.
- [ ] 재현 가이드와 문제 해결 기록 및 영상 장면표와 검토한 캡처 목록을 만들 수 있다.
```

**권장**: 3-5개의 명확하고 검증 가능한 목표

---

## 🛠️ 학습 환경

### 운영 체제
```
OS: Windows
버전: 실습 시 확인
```

### 주요 도구 및 기술 스택
**이 Topic 학습에 필요한 도구들**

```
- PowerShell, Git, Python과 uv
- Gobi 앱, Claude Code
- 연결 실습용 HTTPS 터널
```

### 사전 지식 (Prerequisites)
**이 Topic을 학습하기 전에 알아야 할 것**

```
필수:
- PowerShell에서 명령 실행
- Gobi Personal agent 접근

권장:
- Git 기본 사용
- HTTP, JSON-RPC, bearer token 기초
```

---

## 📚 참조 자료 (Optional)

### 공식 문서
```
- 저장소 문서: https://github.com/gobi-ai/gobi-a2a/tree/main/docs
- A2A 프로토콜: https://a2a-protocol.org/
```

### 튜토리얼 및 강의
```
- 추후 필요 시 추가
```

### 관련 GitHub 저장소
```
- gobi-a2a 공식 저장소: https://github.com/gobi-ai/gobi-a2a
```

### 추가 학습 자료
**파일, 문서, 동영상 등을 `vl_materials/` 폴더에 저장 가능**

```
vl_materials/ 폴더에 추가할 자료:
- 확인한 출처와 버전, 실습 결과, 영상 장면표와 검토한 캡처를 정리한다. README의 연결 구조, Windows 설치 결과, 핵심 소스, 데모 요청과 응답을 캡처한다. 토큰이나 실제 터널 주소 입력 중에는 송출과 캡처를 잠시 멈춘다.
```

---

## 🎓 학습 접근 방식 (Optional)

### 선호하는 학습 스타일
```
- [ ] 이론 먼저, 실습 나중
- [ ] 실습 중심, 필요한 이론만 (권장)
- [x] 이론과 실습 병행
```

### 시간 투자 계획
```
- 주당 학습 시간: 후속 학습 시간은 세션별로 확인
- 학습 가능 요일: 11월 29일 첫 세션, 12월 6일까지 후속 정리
- 1회당 학습 시간: 첫 세션 2시간 (여유 시간 24분 포함)
```

### 특별히 집중하고 싶은 영역

실습 문서는 IT 경험 유무와 관계없이 AI로 무언가를 만들어 보고 싶은 빌더스라운지 멤버가 대상이다. Windows 화면에서 어디를 열고 무엇을 입력하는지, 어떤 결과가 나오면 성공인지, 막히면 무엇을 확인하는지 단계별로 적는다. 코드와 프로토콜의 세부 설명은 더 알아보고 싶은 멤버를 위한 참고로 둔다.

영상은 빌더스라운지 밖의 유튜브 시청자도 대상으로 한다. Gobi나 A2A를 처음 듣는 시청자에게 먼저 쓰임을 설명하고, 같은 샘플 파일의 요청과 결과를 보여 준다. 기술 용어는 처음 나올 때 쉬운 말로 풀이하고 화면에서 봐야 할 부분을 자막이나 확대 화면으로 짚는다.
```
- 제품 개요를 먼저 파악한 뒤 설치한다. 설치한 코드로 실행 방법을 조사하고 작은 실습으로 확인한다.
- README의 연결 구조, Windows 설치 결과, 핵심 소스, 데모 요청과 응답을 캡처한다. 토큰이나 실제 터널 주소 입력 중에는 송출과 캡처를 잠시 멈춘다.
```

---

## 🚀 다음 단계

### 이 파일 작성 완료 후:

1. **Topic 폴더 생성 요청**
   - AI에게 이 파일을 전달
   - "이 topic_starter.md를 바탕으로 Topic 폴더 구조를 만들어주세요" 요청

2. **생성될 폴더 구조**
   ```
   [TopicName]/
   ├── topic_info.md              # 이 파일이 복사됨
   ├── vl_prompts/
   │   ├── roadmap_prompt.md      # Topic 정보가 주입된 프롬프트
   │   └── daily_learning_prompt.md
   ├── vl_roadmap/                # Roadmap 저장 위치
   ├── vl_worklog/                # 학습 일지 저장 위치
   └── vl_materials/              # 참조 자료 저장 위치 (Optional)
   ```

3. **Roadmap 생성**
   - `[TopicName]/vl_prompts/roadmap_prompt.md` 파일을 AI에게 전달
   - AI가 체계적인 학습 로드맵 생성
   - 생성된 로드맵을 `vl_roadmap/` 폴더에 저장

4. **학습 시작!**
   - `daily_learning_prompt.md`로 매일 학습 진행
   - WorkLog 작성으로 진행 상황 추적
   - Retrospective로 지속적 개선

---

## 📝 작성 예시

### 예시 1: MCP Basics 학습
```markdown
## 📌 Topic 기본 정보
Topic 이름: MCP-Basics
설명: Model Context Protocol의 기본 개념과 서버/클라이언트 구현 학습
학습 목적:
- MCP 프로토콜 이해 및 실무 적용
- AI 에이전트와 도구 통합 능력 향상
예상 기간: 3주 (주당 6-8시간)

## 🎯 학습 목표
- [ ] MCP 프로토콜 아키텍처를 설명할 수 있다
- [ ] 간단한 MCP 서버를 직접 구현할 수 있다
- [ ] Claude Desktop과 MCP 서버를 연동할 수 있다
- [ ] 실무 프로젝트에 MCP를 적용할 수 있다

## 🛠️ 학습 환경
OS: Windows 11
주요 도구:
- VS Code
- Python 3.11
- Node.js 20
- Claude Desktop

사전 지식:
필수:
- Python 기본 문법
- JSON 데이터 형식
권장:
- HTTP/JSON-RPC 개념
- TypeScript 기본 (Node.js 서버 구현 시)

## 📚 참조 자료
- MCP 공식 문서: https://modelcontextprotocol.io
- GitHub 저장소: https://github.com/anthropics/mcp
```

### 예시 2: Docker Fundamentals 학습
```markdown
## 📌 Topic 기본 정보
Topic 이름: Docker-Fundamentals
설명: 컨테이너 기술 Docker의 기본 개념부터 실전 활용까지
학습 목적:
- 개발 환경 컨테이너화로 생산성 향상
- 배포 프로세스 자동화
예상 기간: 2주 (주당 5시간)

## 🎯 학습 목표
- [ ] Docker 이미지와 컨테이너 개념을 이해한다
- [ ] Dockerfile을 작성하여 커스텀 이미지를 만들 수 있다
- [ ] docker-compose로 멀티 컨테이너 환경을 구성할 수 있다

## 🛠️ 학습 환경
OS: macOS Sonoma
주요 도구:
- Docker Desktop
- VS Code with Docker extension

사전 지식:
필수:
- Linux 기본 명령어
- 네트워크 기본 개념
```

---

## 💡 작성 팁

### ✅ Do's (권장)
- **구체적으로**: "프레임워크 배우기" → "FastAPI로 RESTful API 구축하기"
- **검증 가능하게**: "이해하기" → "직접 구현할 수 있다"
- **현실적으로**: 예상 기간을 너무 빡빡하게 잡지 않기
- **참조 자료 포함**: 학습에 도움될 링크나 문서 명시

### ❌ Don'ts (지양)
- 너무 광범위한 Topic (예: "프로그래밍 전체")
- 애매한 목표 (예: "잘하기", "많이 배우기")
- 비현실적 기간 (예: "1주일에 전문가 되기")
- 참조 자료 없이 시작

---

## 📞 도움이 필요하신가요?

- VibeLearn AI 방법론 전체: `VibeLearn AI/README.md` 참조
- 빠른 시작 가이드: `VibeLearn AI/GETTING_STARTED.md` 참조
- 문의: solkit70@gmail.com

---

**Template Version**: 1.0
**Created by**: VibeLearn AI Methodology
**Last Updated**: 2025-12-28
