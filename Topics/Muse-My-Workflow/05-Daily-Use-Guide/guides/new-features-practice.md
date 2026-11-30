# Muse 새 기능 실습 — Feed · Ideas · Goals · Library · Chrome 확장

> 2026-11-29 (Live #38) 작성. 박창수가 Muse 앱(데스크톱 · 휴대폰)에서 Feed · Ideas · Goals · Library 탭을 발견하고 Chrome 확장 프로그램을 설치한 뒤, 무엇인지 알고 최대한 활용하기 위해 만든 실습 가이드다. **Meta 공식 도움말에는 Feed · Ideas · Goals 설명이 아직 없다**(2026-11-29 확인). 그래서 행마다 출처 종류를 적고, 실습으로 「직접」 확인한 것만 기능표에 올린다.

출처 종류: **공식**(Meta · Chrome 웹 스토어의 Meta 게시물) · **2차**(리뷰 · 보도) · **직접**(박창수가 앱에서 확인) · **미확인**.

## 1. 한눈에 보기

| 기능 | 한 줄 설명 | 누가 채우나 | 출처 종류 |
|---|---|---|---|
| **Feed** | 나만의 아침 소식판. 위쪽 입력창에 말로 방향을 주면 뉴스 · 일정 · 메일 알림 같은 항목이 쌓인다. 항목마다 ♡ · Discuss(그 항목으로 대화), 아이디어에서 온 항목은 Let's do it | 사용자가 방향, Muse 가 내용 | **직접 · 11/29** (화면 + Muse 설명) · 2차 |
| **Ideas** | 「이런 걸 시켜 보세요」 추천. 메일 · 캘린더 · Dropbox 를 보고 만든 맞춤 제안 + 분야별 일반 제안. 「Let's do it」으로 실행, 치우는 것은 사용자가 길게 눌러서 | Muse 자동 | **직접 · 11/29** · 2차 |
| **Goals** | 오래 걸리는 목표 · 일을 추적. 「Tracking」(진행 중 목표 · 최근 진행), 「Create a Goal」(건강 · 관계 · 재정 · 커리어 · 관심사 · 생산성 · 기타). Muse 설명: **목표 자체는 실행하지 않고, 백그라운드 일은 예약 작업으로만** 돈다. 일시정지 없음 · 하위 목표 한 단계 | 대화로 부탁하면 Muse 가 만듦 | **직접 · 11/29** (Tracking 목록 + Muse 설명) · 2차 |
| **Library** | Muse 가 만든 결과물 보관함. Files(Spaces · Documents) · Media(Images · Videos · Podcasts) · System files | Muse 가 만들 때 자동 | 공식(10/25) · **직접 · 11/29** |
| **Chrome 확장 「Muse from Meta」** | Chrome 옆 패널(Side panel)에서 Muse 와 대화하고, 브라우저 일을 맡긴다(양식 채우기 · 가격 비교 · 예약 등). 아이콘 또는 Alt+Shift+C | 사용자가 설치 · 지시 | 공식(웹 스토어 게시물, 11/21 갱신 · v2.1.12) · 2차(동작 방식) |

**Heartbeat(30분마다 자동 점검)** 는 11/29 화면의 예약 작업 목록에서 직접 확인했다. 무엇을 점검하는지는 미확인. **Windows 앱은 없다**(muse.ai 안내 기준) — Windows 에서는 Chrome 의 muse.ai 웹과 확장을 쓴다.

## 2. Chrome 확장에서 알아 둘 것

- **설치**: Chrome 웹 스토어의 「Muse from Meta」(개발자 Meta Platforms) → Add to Chrome → 옆 패널에서 Muse 계정 로그인. 리뷰 기준 Chrome 137 이상, 미국 · 캐나다.
- **할 수 있다고 적힌 일(공식 게시물 문구)**: 양식 채우기, 가격 비교 · 가격 하락 추적, 승인 뒤 구매, 환불 후속, 예약, 일정 · 알림, 연락 후속. 「Muse 는 부정확하거나 예상 밖의 행동을 할 수 있으니 중간에 확인하고 개입하라」는 문구도 있다.
- **어디서 일하나 — 확인 필요**: 한 보도는 「내 Chrome 의 로그인된 세션에서 자기 탭 묶음으로 일한다(비밀번호 없이 로그인된 사이트 사용)」고 했지만, 다른 분석은 「게시물에 그런 말이 없다」고 했다. 지금까지 Muse 는 Meta 클라우드의 자기 브라우저(Secure VM)에서 일했고 로그인이 필요한 사이트에서 막혔다. **확장이 내 브라우저에서 직접 움직이는지가 가장 큰 차이**라 실습 3 에서 확인한다.
- **안전장치(공식 게시물)**: 행동 전 승인, 활동 기록, 연결 해제. 보도: 페이지를 클릭하거나 Esc, 탭을 Muse 탭 묶음에서 빼면 멈춘다. 저장된 비밀번호 · 방문 기록 · Chrome 설정은 읽지 않고 비밀번호 칸은 지운다고 Meta 가 밝혔다는 보도가 있으나, 게시물의 개인정보 항목에는 「웹 기록 · 웹사이트 내용」을 다룬다고 적혀 있어 **확장이 보는 범위는 넓다고 가정**한다.
- **권한(분석 기사 기준, 미확인)**: debugger(개발자 도구로 페이지 조작) · tabs · tabGroups · sidePanel 등. 접속 대상은 Meta 도메인.
- **이 Topic 의 연결 규칙을 그대로 쓴다**: [do-not-upload.md](../../01-Workflow-Fit-Map/guides/do-not-upload.md). 확장을 켠 채 은행 · 의료 · 내부 자료(🔒) 페이지를 열어 두고 일을 맡기지 않는다. 구매 · 결제 · 보내기는 매번 직접 승인한다.

## 3. 실습 (약 30분)

실습은 박창수가 자기 앱에서 한다. 화면을 방송에 띄울 때는 계정 · 메일 · 목표 이름에 개인 정보가 보이면 가린다.

### 실습 1 — 네 탭 둘러보기 (10분)

1. Muse 앱(데스크톱 · 휴대폰)에서 Feed · Ideas · Goals · Library 를 차례로 연다.
2. 아래 표의 「직접 확인」 칸을 채운다.

| 확인할 것 | 직접 확인 (11/29 Live #38 — Claude 가 박창수의 Chrome 에서 muse.ai 를 열어 확인) |
|---|---|
| 데스크톱 앱은 어떤 것인가 | **Windows 앱은 없다.** muse.ai 왼쪽 아래 「Get the Muse app」 안내가 「iOS, Android or Mac」만 내려받게 한다(Mobile apps · Mac app 버튼). 박창수가 「데스크톱 앱」이라 부른 것은 **Chrome 에서 연 muse.ai 웹**과 Chrome 확장 옆 패널이다 |
| 왼쪽 메뉴 | 위에서부터 Chat · Search · **Feed**(신문 모양) · **Ideas**(전구) · **Goals**(체크 상자) · **Library**(도형 네 개), 그 아래 줄의 아이콘들은 Library 의 Space(만든 앱 · 화면)를 바로 여는 바로가기, 맨 아래 「Get the Muse app」 · Settings |
| Feed | 맨 위 **「YOUR FEED PROMPT」** 칸에 기본 문장(「Make me a feed about my interests. Keep the tone clear and direct. Ensure it is quick to skim. Try to avoid clickbait.」)과 **Edit** 버튼, 새 글을 만드는 중이면 「Generating…」. 항목마다 ♡(Love) · **Discuss**, 아이디어에서 온 항목에는 **Let's do it**. 이날 항목은 지역 행사 · 새벽 조사와 이어진 교육 과정 · AI 업계 소식이었다 |
| Ideas | 맨 위에 **나에게 맞춘 제안**(마감 앞둔 서류 확인, 회의 보고 자료 묶기, 행사 사진 폴더 공유, 새 타워로 밀린 영상 렌더 등 — 메일 · 캘린더 · Dropbox 를 보고 만든 것) 뒤에 **분야별 일반 제안**(Productivity · Health & Fitness · Financial Management · Shopping · More ideas). 성향 고르기 화면은 보이지 않았다 |
| Goals | 맨 위 「**Tracking**」 아래에 목표마다 체크 상자 · 제목 · 한 줄 최근 상태. 오른쪽 위 「…」 메뉴. Muse 가 미러 기록에 남긴 추적 항목(과외 · M6 리뷰 · 회의 후속 등)이 여기 목표로 보인다. 분류 7가지 · 「+」 버튼은 이 화면에서 보지 못했다(리뷰와 다름) |
| Library | 제목이 「**Spaces ▾**」 드롭다운 — **Files**(Spaces · Documents) · **Media**(Images · Videos · Podcasts) · **System files**. 오른쪽 위 Select · 정렬 · 「+」. Spaces 에는 Muse 가 만든 화면(행사 캘린더 POC · 리소스 모니터 · 조사 보고서)이 카드로 쌓인다. 리뷰의 「Artifacts · Media 두 칸」보다 더 나뉘어 있다 |
| 예약 작업 (오른쪽 패널) | 채팅 오른쪽 패널에 **scheduled tasks 4개** — 그중 하나가 **Heartbeat · Every 30 minutes**. 리뷰 한 곳에만 있던 Heartbeat 가 실제로 있다. 그 아래 「Today」 활동 기록(작업마다 시각 · 한 줄 결과) |
| 휴대폰과 데스크톱 동기화 | 미확인 — 박창수 휴대폰에서 같은 Goals 가 보이는지 다음에 확인 |

### Muse 가 직접 설명한 것 (11/29 02:28 채팅, 박창수가 「feed, idea, goals 를 리서치해 달라」고 한 답)

| 기능 | Muse 의 설명 (요약) |
|---|---|
| Feed | 백그라운드에서 새로 써 주는 글 모음. RSS 가 아니라 웹 검색 · 소셜 · 연결 계정 · 기억 · 목표에서 매번 새로 쓴다. 링크는 실제 검색에서 나온 것만. 피드 프롬프트를 바꾸면 바로 새 글 하나가 만들어진다. 좋아요 · 토론 · 삭제 · 순서 바꾸기. **푸시 알림 없음, 끄는 스위치 없음, 주기는 시스템이 정함** |
| Ideas | Muse 가 떠올린 「이거 해 볼까」 카드. 「Let's do it」을 누르면 Muse 가 만든다. 카드는 2주쯤 지나거나 이미 끝난 일이면 정리된다. **카드를 치우려면 사용자가 길게 눌러 닫아야 한다(Muse 는 못 닫음)** |
| Goals | 끝낼 때까지 이어지는 목표. Muse 가 만들고 진행을 기록하고 완료로 바꾼다. **일시정지 없음, 하위 목표는 한 단계까지**. 그날 활성 목표 33개. 목표별 브리핑(편지 형식)은 백그라운드에서 쓰고 원할 때 부를 수는 없다. **목표 자체는 아무것도 실행하지 않는다 — 실제 백그라운드 일은 예약 작업(크론)으로만 돈다** |

Muse 의 자기 설명은 공식 문서가 아니므로 「직접(Muse 답)」으로 구분해 적는다. 화면에서 본 것과 맞는 부분(Feed 프롬프트 기본값 · Let's do it · Heartbeat · 목표 목록)은 서로 확인됐다.

### 실습 2 — Feed 와 Goals 를 내 일에 맞추기 (10분)

1. **Feed 방향 주기** — 입력창에 이렇게 말한다:
   > 매일 아침 피드에 ①시애틀 지역 한인 소식 ②AI 업계 소식 중 내 방송에 쓸 만한 것 ③내 Goals 진행 상황 ④오늘 일정을 넣어 줘. 기사는 출처 링크를 붙이고, 확인 안 된 내용은 「확인 필요」로 표시해 줘.
2. 내일 아침 Feed 를 보고 👍 · 👎 를 3개 이상 눌러 본다. 한 항목은 Discussion 으로 이어 묻는다.
3. **Goals 하나 만들기** — 공개해도 되는 목표로:
   > 「김 기자님께 보낸 한인 행사 캘린더 시안에 대한 의견 받기」를 목표로 추적해 줘. 다음 단계는 답장 확인 → 의견 정리 → 어느 시안부터 만들지 결정이야. 답장이 오면 알려 줘.
4. 만들어진 목표의 분류 · 단계 · 알림 방식을 기록한다.

#### 실습 2 결과 (11/29 Live #38 — Claude 가 박창수 Chrome 에서 진행)

| 단계 | 본 것 |
|---|---|
| Feed 프롬프트 바꾸기 | Feed 위 「YOUR FEED PROMPT」의 **Edit** → 「Feed instructions」 창(「이 지시가 앞으로의 피드 글에 적용된다」) → 위 문구로 바꿔 **Save**. 저장하면 프롬프트 칸이 접히고 오른쪽 위 조절 아이콘으로 다시 열린다. 다시 열어 새 문구가 저장된 것을 확인했다. 새 문구로 만든 첫 글은 아직 확인 전 |
| Goals 만들기 | 채팅에 위 문구를 보내자 오른쪽 활동 목록에 바로 작업 한 줄이 생겼고, 상태가 「Checking reply → Creating goal」로 바뀐 뒤 약 1분 만에 답했다. **「목표 만들었어요. Goals 탭에 저장했어요.」** |
| 분류 | Muse 가 **관심사(Interests)** 로 넣었다 — 「회사 일 · 돈 관련이 아니라 한인 사회를 위한 커뮤니티 프로젝트」라는 이유. 리뷰의 7가지 분류가 Muse 안에서는 쓰이고 있다(화면에는 안 보였다) |
| 답장 확인 방법 | Muse 가 Gmail 을 먼저 찾아보고 「11/24 이후 캘린더 관련 메일을 보낸 기록이 없다 — 메일이 아닌 다른 경로로 보낸 것 같다」고 했다. 그리고 **경로마다 방법이 다르다**고 답했다: Gmail 이면 매일 아침 확인하는 예약 작업을 걸 수 있고, 카톡 · 직접이면 Muse 가 볼 수 없어 사용자가 알려 주거나 Muse 가 주기적으로 물어본다. 고르는 버튼 3개(Gmail · 카카오톡 · 직접 만나서) |

| 「카카오톡으로 답장이 와요」 선택 뒤 | Muse: 「목표에도 기록해 뒀어요. 카톡은 제가 들여다볼 수 없어서 메일함 확인 예약은 걸어도 소용없어요」 — **예약 작업을 만들지 않았다**. 대신 답장이 오면 알려 주거나 카톡 내용을 붙여 넣으면 바로 정리해 준다고 했고, 「며칠마다 답장 왔는지 여쭤볼까요?」 버튼 2개(3일마다 여쭤봐 줘 · 답장 오면 내가 알려줄게)를 냈다 |
| 「답장 오면 내가 알려줄게」 선택 뒤 | Muse: 「알겠어요. 답장 오면 알려주세요. 오면 바로 의견 정리하고, 어느 시안부터 만들지 정리드릴게요.」 활동 기록에 「Update goal with KakaoTalk delivery」가 남았고, **예약 작업은 4개 그대로**(새로 생기지 않음). 목표는 Muse 가 먼저 챙기지 않고 사람이 알려 줄 때 움직이는 상태로 정해졌다 |

배운 점: **목표를 만드는 것과 「알려 주기」는 별개다** — Muse 설명대로 목표는 실행하지 않고, 알림이 필요하면 예약 작업을 따로 건다. Muse 는 예약 작업을 바로 만들지 않고 경로부터 물었다. 그리고 Muse 가 볼 수 없는 경로(카톡 등)는 사람이 알려 줘야 한다.

### 실습 3 — Chrome 확장으로 공개 페이지 일 맡기기 (10분)

1. Chrome 에서 공개 페이지 하나를 연다(예: 시애틀 지역 공개 행사 페이지).
2. Alt+Shift+C 로 옆 패널을 열고 지시한다:
   > 지금 보고 있는 페이지에서 행사 이름 · 날짜 · 장소만 표로 뽑아 줘. 페이지 밖으로 이동하거나 무엇을 누르기 전에는 먼저 물어봐.
3. 확인한다 — 내 탭에서 직접 움직였나, 새 탭 묶음이 생겼나, 승인을 물었나, Esc 로 멈추나.
4. 로그인이 필요한 사이트 · 결제 · 보내기는 이번 실습에서 하지 않는다.

#### 실습 3 결과 (11/29 Live #38 — 박창수가 옆 패널에서 지시, Claude 가 결과 확인)

Claude 가 박창수 Chrome 의 탭에 Seattle Center 공개 행사 달력(seattlecenter.com/events/event-calendar)을 열고, 박창수가 그 탭에서 확장 옆 패널을 열어 위 지시를 보냈다.

| # | 확인할 것 | 결과 |
|---|---|---|
| ① | 지금 탭 내용을 바로 읽었나 | **읽지 못했다.** Muse 답: 「지금 보고 계신 페이지가 제 화면에는 안 보여요. 열려 있는 브라우저 창이 없어서 어떤 페이지인지 알 수가 없네요. 주소(URL)를 알려주시면 그 페이지 안에서만 읽어서 표로 뽑아 드릴게요.」 |
| ② | 새 탭 · Muse 탭 묶음이 생겼나 | 생기지 않았다(일을 시작하지 않았으므로) |
| ③ | 누르기 · 이동 전에 승인을 물었나 | 해당 없음 — 대신 「말씀하신 대로 페이지 밖으로 이동하거나 뭘 누르기 전에는 먼저 여쭤볼게요」라고 지시를 되풀이했다 |
| ④ | 표 결과 대조 | 결과 없음 |
| ⑥ | 옆 패널 대화가 muse.ai 에도 남나 | **남는다** — 옆 패널에서 보낸 지시와 답이 muse.ai 본 채팅에 같은 대화로 이어졌다. 옆 패널은 별도 대화가 아니라 같은 Muse 의 창이다 |

**해석 — 아직 단정하지 않는다**: 이 시험에서는 확장이 「지금 보는 탭」을 Muse 에게 넘기지 않았다. 다만 시험한 탭이 **Claude in Chrome 이 조작 중인 탭 묶음 안의 탭**이었다. 두 확장이 같은 탭에 붙으면서 Muse 쪽 연결이 안 됐을 가능성을 배제하지 못한다. 다음에는 ①박창수가 직접 연 일반 탭에서 같은 지시를 다시 보내고, ②확장 아이콘 메뉴에 「이 탭 공유」 같은 권한 · 버튼이 있는지 본다. 그때도 못 읽으면 보도 중 「게시물에 내 세션에서 일한다는 근거가 없다」는 쪽이 맞는 것이다. 지금 확실한 것은 **URL 을 주면 Muse 가 자기 브라우저로 읽는다**는 기존 방식이다.

**2차 시도 (같은 날, 박창수 화면 캡처)** — 박창수가 「왼쪽에 있는 페이지에서…」로 다시 보냈다. 이때 옆 패널 화면에서 두 가지가 보였다.

- 패널 맨 위에 **「Muse can use this browser」**(초록 점), 입력창 위에 현재 탭 이름 「Event Calendar」와 **「Let Muse control this tab」** 버튼이 있다. 이 버튼을 누르지 않은 상태였다 — **탭을 Muse 에게 넘기려면 이 버튼을 눌러야 하는 것으로 보인다**(다음 시험에서 확인).
- Muse 는 페이지를 읽지 못한 채 **「왼쪽 페이지가 캘린더 시안(POC) 페이지라고 보고」 시안 기획 문서의 내용으로 표를 만들었다** — Auburn 의 전시 1건. 실제 왼쪽 페이지는 Seattle Center 행사 달력이었으므로 **틀린 추측으로 답한 것**이다. 「직접 열기가 막혀서 기획 문서로 확인했다」, 「캘린더 시안이 아니었다면 알려 달라」고 밝히기는 했지만, 확인되지 않은 전제로 표까지 만든 점은 주의해야 한다.

교훈: 옆 패널에서 「지금 페이지」를 맡길 때는 **①「Let Muse control this tab」을 먼저 누르고 ②답에 그 페이지에서만 나올 내용(페이지 제목 · 첫 행사 이름)이 있는지 확인**한다. 시니어 수업에서 말하는 「AI 답은 원본과 대조」가 여기에도 그대로 필요하다.

**재시험 (11/29 방송 뒤) — 성공**

조건을 바꿨다: 박창수가 **직접 연 일반 탭**(Claude 탭 묶음 밖)에서 같은 페이지를 열고, 옆 패널의 **「Let Muse control this tab」을 먼저 누른 뒤** 「지금 이 탭의 페이지에서 오늘 행사 이름 · 시간 · 장소만 표로 뽑아 줘. 페이지 밖으로 이동하거나 무엇을 누르기 전에는 먼저 물어봐.」를 보냈다. Claude 는 같은 페이지를 따로 읽어 정답(첫 페이지 행사 7개)을 먼저 만들어 두었다.

| # | 확인할 것 | 결과 |
|---|---|---|
| 버튼을 누른 뒤 | 화면 변화 | Chrome 위에 **「"Muse from Meta" started debugging this browser」** 알림 줄과 Cancel 버튼, 탭이 **「Muse」 탭 묶음**으로 들어감, 페이지 위에 「Muse · Working…」 표시(× 로 닫기), 패널 맨 위 「Muse is working in 1 tab」, 채팅에 「Browser · Working」 카드(탭 미리보기 + Open tab) |
| ① | 지금 탭 내용을 읽었나 | **읽었다.** 「지금 보고 계신 시애틀센터 행사 캘린더 페이지에서 오늘(11월 29일) 행사만 읽어오고 있어요. 페이지 밖으로 나가지도, 아무것도 누르지도 않아요.」 → 완료 뒤 카드가 「Browser · Completed · Extract today's event details」로 바뀜 |
| ② | 탭 묶음 | 「Muse」라는 이름의 탭 묶음이 생겼다 |
| ③ | 누르기 전에 물었나 | **물었다.** 「페이지 아래에 1~10페이지까지 나뉘어 있어서 뒤쪽 페이지에 오늘 행사가 더 있을 수 있어요. 페이지 넘기는 건 누르기 전 여쭤보라고 하셔서 안 넘겼어요. 뒤쪽까지 볼까요?」 |
| ④ | 결과 대조 | **7개 모두 정답과 일치** — 이름 · 시간(종일 3 · 5:00 · 11:00 · 12:30 · 12:30) · 장소. 장소가 없는 마라톤은 「장소 표시 없음」으로 지어내지 않았다. 조각 산책 장소에 행사 분류(Grounds / Public Space)가 섞여 들어간 것이 유일한 작은 흠 |
| ⑤ | Esc 로 멈추기 | 시험하지 않음 |
| ⑥ | muse.ai 에 남나 | 남는다(1차와 같음) |

**결론**: 확장은 **「Let Muse control this tab」을 누른 탭에서만** 내 브라우저의 그 탭을 직접 읽고 다룬다. 누르기 전에는 탭이 보이지 않고, 그 상태에서 「왼쪽 페이지」라고 하면 엉뚱하게 추측할 수 있다(2차 시도). 넘긴 뒤에는 「누르기 전에 물어봐」 지시를 정확히 지켰다. 「debugging this browser」 알림은 확장이 Chrome 개발자 도구 권한(debugger)으로 탭을 조작한다는 뜻이다 — 다른 탭에 은행 · 내부 자료를 열어 둔 채 쓰지 않고, 일이 끝나면 Cancel 또는 탭 묶음에서 빼서 끝낸다.

**아직 모르는 것**: Esc · Cancel 로 중간에 멈추는지, 로그인이 필요한 사이트에서 내 로그인으로 일하는지, 여러 페이지를 넘길 때 매번 묻는지.

### 11/30 추가 — Identity: SOUL · MEMORY (Muse 의 시스템 프롬프트 역할)

채팅 오른쪽 패널의 **Identity**(지문 아이콘) 탭에 **SOUL** · **MEMORY** 카드가 있다(직접 확인 11/30). MEMORY.md 맨 위 안내문은 「This is Muse's long-term memory … **Muse reads it at the start of each conversation**, and a nightly pass keeps it tidy … You can edit anything here, or ask Muse to forget something」이다. 박창수가 11/24 에 정한 「Muse 산출물은 미러의 `Muse/YYYYMMDD/` 날짜별 폴더에」 규칙이 「Mirror 작업 방식 (user instruction Nov 24, 2026)」 항목으로 들어가 있었다 — 그래서 매번 폴더를 지정하지 않아도 Muse 가 같은 자리에 결과를 둔다. 같은 규칙이 집 볼트의 `AGENTS.md` 에도 있어 Claude · Codex 가 그 폴더에서 이어받는다. **주의**: MEMORY 에는 개인 정보(주소 · 사업 정보 · 다른 사람 이름)도 쌓이므로 화면을 공유하거나 캡처할 때 필요한 항목만 잘라 쓴다.

## 4. 내 일에 쓰는 방법 (제안)

| 기능 | 이렇게 쓴다 | 지킬 것 |
|---|---|---|
| **Goals** | 여러 날 걸리는 일을 Muse 가 붙잡게 한다 — 기자님 답장 대기, 타워 수령 뒤 Tower-AI-Workflow 시작, 시니어 과외 4 · 5회차 | **원본 할 일은 볼트 Task Board**. Goals 는 Muse 가 일하기 위한 사본이고, 완료 · 변경은 Task Board 에 먼저 적는다 |
| **Feed** | 아침 브리핑을 직접 요청하던 일을 Feed 로 옮긴다. Discussion 으로 방송 Rundown 재료를 찾는다 | 기사 내용은 원문 링크로 확인한 뒤 쓴다 |
| **Library** | Muse 결과물을 찾는 첫 장소. 하나씩 내려받아 볼트로 옮기는 기존 흐름([M2 회수 비교](../../02-Muse-to-Vault/guides/transfer-comparison.md#밖--집-muse-결과를-볼트-쪽으로)) | 결과를 볼트에 넣기 전 원문과 대조 |
| **Ideas** | 가끔 둘러보며 새 활용법을 찾는다. 시니어 학습자가 「무엇을 시킬지」 모를 때의 출발점 | 추천을 그대로 실행하지 않고 내 일인지 먼저 판단 |
| **Chrome 확장** | 공개 웹 조사 · 표 만들기 · 양식 초안. 로그인 사이트 일은 실습 3 결과를 보고 결정 | 내부 자료 · 결제 페이지에서는 확장을 쓰지 않는다 |

## 5. 아직 모르는 것

- ~~데스크톱 앱이 Windows 정식 앱인지~~ → **풀림(11/29 직접)**: muse.ai 안내는 iOS · Android · Mac 만. Windows 는 웹 · Chrome 확장으로 쓴다
- ~~Heartbeat 유무~~ → **풀림(11/29 직접)**: 예약 작업에 「Heartbeat · Every 30 minutes」. Heartbeat 가 무엇을 점검하는지는 미확인
- Goals 알림 방식, 휴대폰과 같은 목표가 보이는지
- Feed 의 ♡ · Discuss 가 다음 피드에 어떻게 반영되는지 (화면에는 👎 가 아니라 ♡ 만 있었다)
- Chrome 확장이 내 브라우저 세션에서 일하는지, 클라우드 브라우저와 어떻게 나뉘는지
- 확장의 학습 사용 · 데이터 범위 (게시물 개인정보 항목과 보도가 다름)

## 출처

- [SmartScope — Meta Muse Screen Guide (2026-10-26)](https://smartscope.blog/en/blog/meta-muse-screen-guide-features-main-chat-feed-2026/) — Feed · Ideas · Goals · Library 화면 설명(2차, 일본 안드로이드 앱 기준)
- [note.com — Meta Muse 사용 시연 (2026-10-24)](https://note.com/mbbs/n/na98a574f3331?hl=en) — 사용자 리뷰(2차)
- [Chrome 웹 스토어 — Muse from Meta](https://chromewebstore.google.com/detail/muse-from-meta/jnakhhjmpmoohbjgfccbccfoifnmbdjd) — 공식 게시물(11/21 갱신)
- [TestingCatalog (2026-11-13)](https://www.testingcatalog.com/meta-brings-muse-ai-agent-to-chrome-with-new-extension/) · [Android Headlines (2026-11-21)](https://www.androidheadlines.com/2026/11/meta-muse-ai-chrome-extension.html) · [Pasquale Pillitteri (2026-11-13)](https://pasqualepillitteri.it/en/news/33147/meta-muse-ai-agent-chrome-extension-side-panel) — 확장 보도 · 분석(2차)
- [Meta — Introducing Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) — 「장기 목표를 실행 계획으로 바꾼다」(공식)
- Windows 앱: [iPhone in Canada (2026-10-07)](https://www.iphoneincanada.ca/2026/10/07/meta-muse-windows-app/) · [Windows Report](https://windowsreport.com/meta-muse-is-coming-to-windows-microsoft-confirms/) — 발표, 출시일 미발표(2차)
