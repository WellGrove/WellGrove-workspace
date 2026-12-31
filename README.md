# WellGrove workspace

WellGrove가 서비스를 만드는 과정을 기록하는 문서 저장소입니다.
문제를 어떻게 정의했고, 무엇을 왜 결정했고, 결과가 어땠는지를 티켓 단위로 남깁니다.
코드는 각 서비스의 코드 레포에 있고, 이 레포에는 문서만 둡니다.

## 원칙

- 기술보다 문제 정의를 먼저 한다.
- 작게 만들어 빨리 내놓는다(MVP 출시).
- 결정은 이유와 버린 선택지까지 함께 기록한다.
- 끝난 기록은 고치지 않는다. 결정이 바뀌면 새 티켓으로 남긴다.

문서를 쓰는 규칙은 [CLAUDE.md](CLAUDE.md)에 있습니다.

## 서비스 전제

첫 서비스는 **AI 챗봇과 기록을 결합한 멘탈 케어**다(2026-12-12 확정).

- 사용자가 AI 챗봇에게 마음을 털어놓으면, 그 대화가 본인만 보는 비공개 기록으로 쌓인다.
- AI는 지난 이야기를 이어받아 사용자의 성찰을 돕는다. 챗봇은 들어오는 입구이고, 기록은 쌓이는 자산이다.
- 개발자님 결정 원문: "A로 하자"
- 간판: "AI에게 털어놓은 이야기가 다른 사람에게 공개되지 않는 기록으로 쌓이고, 지난 이야기를 이어 함께 돌아봐요." 간판 아래에는 AI와 외부 AI 사업자가 대화를 처리한다는 사실을 밝히는 보조 문구를 붙인다. 첫 출시 필수 안전장치 14개, 금지 기능·표현은 [T-9 결정 문서](<_common/[T-9] [기획] AI 멘탈 케어 챗봇 전제 - 간판 문구와 의료 경계/간판을 기록 중심 문장으로 정한 이유.md>)에 있다(2026-12-13 확정, 개발자님 결정 원문: "①로 진행한다").
- 해결할 문제: 「지난 이야기를 이어받지 못하거나, 무엇이 기억되는지 정할 수 없다」 → 「털어놓은 이야기가 어디 남는지 몰라 걸러 말한다」 → 「받아 주지 못하는 대화」 순이다. 첫 출시는 첫째와 둘째 문제를 중심으로 설계하고, 성공 판단은 첫째 문제 하나로 한다. 근거는 [T-10 결정 문서](<_common/[T-10] [리서치] 해결할 문제 선정 - AI 챗봇 멘탈 케어 니즈와 벤치마킹/해결할 문제를 이어받기·기억 중심의 세 문제로 정한 이유.md>)에 있다(2026-12-22 확정, 개발자님 결정 원문: "너의 1번 추천 사항으로 진행한다.").

티켓을 시작할 때는 범위와 비교 대상이 이 전제와 맞는지 먼저 확인한다. T-4 등 앞선 문서의 "기록·성찰형"이라는 표현은 이 전제를 다 담지 못했다. 그 차이를 확인하지 않아 [T-5](https://github.com/WellGrove/WellGrove-workspace/issues/5)가 중단됐다.

## 시스템 아키텍처

> 2026-12-31 초안. 설계 단계이며 아직 구현하지 않았다. 점선은 아직 정하지 않았거나 나중에 더할 것이다.

```mermaid
flowchart TB
    subgraph CLIENT["클라이언트 계층"]
        APP["챗봇 앱<br/>React Native"]
    end

    subgraph SERVER["서버 계층"]
        subgraph CHAT["ChatBot Service"]
            CHATAPI["챗봇 서버<br/>NestJS<br/>대화 · 기록 · 기억"]
        end
        subgraph CORE["Core System"]
            COREAPI["Core 서버<br/>Kotlin · Spring Boot<br/>회원 확인"]
            LOGIN["Login Module<br/>Spring Authorization Server"]
            COREAPI --- LOGIN
        end
    end

    subgraph DATA["데이터베이스 계층"]
        CHATDB[("챗봇 DB<br/>PostgreSQL")]
        COREDB[("Core DB<br/>PostgreSQL")]
    end

    subgraph EXTERNAL["외부 서비스"]
        LLM["외부 LLM<br/>사업자 미정"]
        GOOGLE["구글 로그인"]
        SOCIAL["다른 소셜 로그인<br/>추후 연동"]
    end

    APP -->|"대화"| CHATAPI
    APP -->|"로그인 시작"| LOGIN
    CHATAPI -->|"로그인 결과 확인<br/>회원 번호만 받음"| COREAPI
    CHATAPI --> CHATDB
    COREAPI --> COREDB
    CHATAPI -.->|"답변 요청"| LLM
    LOGIN --> GOOGLE
    LOGIN -.-> SOCIAL
```

- Core는 회원과 로그인만 맡는다. 대화와 기억은 챗봇 쪽에만 두고 Core로 보내지 않는다.
- 서비스마다 데이터베이스를 따로 두고, 다른 서비스의 데이터베이스를 직접 읽지 않는다.
- 앱은 로그인 뒤 일회용 코드만 받는다. 챗봇 서버가 그 코드로 Core에서 결과를 받아 확인한다.

## 에이전트 구조

> 2026-12-31 초안. 사람인 개발자님이 결정하고, 에이전트는 선택지와 추천을 낸다.

```mermaid
flowchart TB
    DEV(["개발자님<br/>모든 결정"])
    TOP["Top Master Agent<br/>전체 현황 · 서비스 전제 · 질문 모으기"]
    DEV <--> TOP

    TOP --> COREM["core-system<br/>Master Agent"]
    TOP --> CHATM["chatbot<br/>Master Agent"]
    TOP --> UIM["ui-ux<br/>Master Agent"]
    TOP --> MKTM["marketing<br/>Master Agent"]

    subgraph MKT["마케팅 레포 셋"]
        PLAN["marketing-planning"]
        SNS["marketing-sns"]
        DESIGN["marketing-design"]
    end
    MKTM --> PLAN
    MKTM --> SNS
    MKTM --> DESIGN

    COREM --> TL
    CHATM --> TL
    UIM --> TL
    MKTM --> TL
    TL["TL Agent<br/>티켓마다 하나"]

    subgraph SUB["Sub Agent: 필요한 단계만 연다"]
        direction LR
        SCRIBE["Scribe<br/>기록"]
        ANALYST["Task Analyst<br/>조사 · 설계"]
        BUILDER["Builder<br/>구현"]
        REVIEW["Adversarial Review<br/>반대 검토"]
        AIQA["AI QA<br/>시험"]
        HUMANQA["Human QA<br/>사람 확인 안내"]
    end
    TL --> SUB
```

- 마스터는 레포마다 하나이고, 마케팅은 레포 셋을 마스터 하나가 맡는다.
- TL과 Sub는 티켓마다 새로 연다. 그림에서는 한 번만 그렸다.

## 레포 구조

```
WellGrove-workspace/
├─ README.md                 # 이 문서. 목적, 원칙, 역할 표, 서비스 목록, 티켓 목록
├─ CLAUDE.md                 # 사람과 AI가 문서를 쓸 때 지킬 규칙
├─ _templates/
│  └─ ticket/                # 새 티켓을 만들 때 복사하는 양식
│     ├─ situation&task.md
│     ├─ action.md
│     ├─ result.md
│     └─ decision.md         # "~한 이유.md"를 쓸 때 복사
├─ 업무일지/                  # 하루 업무 기록. <연도>년/<월>월/<일>일_업무일지.md
├─ _common/                  # 여러 서비스에 걸치는 티켓
│  └─ [T-n] [작업 종류] 대제목 - 중제목/
├─ _marketing/               # 마케팅 부서 티켓과 공통 규칙 (작업물은 마케팅 레포에)
│  └─ 공통 규칙.md
├─ _core-system/             # 공통 시스템(WellGrove Core) 티켓 (첫 티켓과 함께 생성)
└─ <service-name>/           # 서비스별 티켓. 첫 서비스는 chatbot/ (첫 티켓과 함께 생성)
   └─ [T-n] [작업 종류] 대제목 - 중제목/
      ├─ situation&task.md   # 배경, 문제, 목표, 완료 기준
      ├─ action.md           # 진행 과정
      ├─ result.md           # 결과와 수치
      └─ ~한 이유.md          # 결정 문서 (0개 이상)
```

티켓 하나는 디렉토리 하나입니다. 모든 티켓은 이 레포의 GitHub 이슈로 발행하며, `T-번호`는 이슈 번호와 같습니다.

### 예시

> 형식 예시이며 실제 결정이 아닙니다.

```
mood-journal/
└─ [T-3] [리서치] 해결할 문제 선정 - 스트레스와 기분 관리 시장 니즈와 벤치마킹/
   ├─ situation&task.md
   ├─ action.md
   ├─ result.md
   ├─ 조사 대상 서비스를 한정한 기준을 정한 이유.md
   ├─ 문제 후보 중 1순위를 고른 이유.md
   └─ MVP 데이터 범위를 정한 이유.md
```

## 역할 표 (How an Engineer Works)

티켓 목록의 "카테고리"와 "상세 과업" 칸은 이 표를 따릅니다.

| 카테고리 | 상세 과업 | 하는 일 |
|---|---|---|
| 전략 | 사업 기획 | 문제 정의, 수익 모델, 목표 지표 설정 |
| | 규제·개인정보 | 비의료 웰니스 경계, 동의, 데이터 보호 원칙 검토 |
| 리서치 | 고객 니즈 시장 조사 | 인터뷰, 설문, 앱 리뷰 분석으로 니즈 파악 |
| | 벤치마킹 서비스 분석 | 유사 서비스의 기능, 가격, AI 활용 비교 |
| | 라이벌 서비스 모니터링/조사 | 경쟁 서비스의 업데이트와 반응 추적 |
| 마케팅 | 포지셔닝·메시지 | 서비스 소개 문장과 차별점 정의 |
| | SNS 업로드 | 콘텐츠 제작과 게시 |
| | 사용자 모집 | 베타 사용자 확보, 커뮤니티 운영 |
| 프로덕트 | 기획 | 기능 정의, 우선순위, MVP 범위 결정 |
| | UI/UX | 화면 흐름과 디자인 |
| | QA | 테스트 계획과 품질 확인 |
| | Builder (구현) | 설계, 백엔드·클라이언트 개발, AI 연동 |
| 운영 | CS 대응 | 사용자 문의와 피드백 처리 |
| | 모니터링 | 서버 상태, 오류, AI 비용 추적 |
| | 작업 환경 | 문서 저장소, 작업 규칙, 협업 도구 정비 |

## 서비스 목록

| 서비스 | 디렉토리 | 코드 레포 | 상태 |
|---|---|---|---|
| AI 챗봇 (서비스 이름 미정) | `chatbot/` | [WellGrove-chatbot](https://github.com/WellGrove/WellGrove-chatbot) (공개) | 개발 시작 전 |

챗봇의 개발, 세부 기획, 출시 준비는 `WellGrove-chatbot [Master Agent]`가 맡는다. 여러 서비스에 걸치는 결정과 서비스 전제는 workspace 마스터가 맡는다(2026-12-30).

### 공통 시스템

| 시스템 | 디렉토리 | 코드 레포 | 하는 일 | 상태 |
|---|---|---|---|---|
| WellGrove Core | `_core-system/` | [WellGrove-core-system](https://github.com/WellGrove/WellGrove-core-system) (공개) | 여러 서비스가 함께 쓰는 가입, 로그인, 로그인 확인. 대화는 두지 않는다 | 개발 시작 전 |

Core는 `WellGrove-core-system [Master Agent]`가 맡고, 챗봇과 함께 먼저 만든다(2026-12-30, 개발자님 결정 원문: "대화는 Core에 두지 않아야 하는 것에 동의한다. 작은 Core와 챗봇을 함께 먼저 구축하자").

### 화면 설계

| 레포 | 하는 일 |
|---|---|
| [WellGrove-ui-ux](https://github.com/WellGrove/WellGrove-ui-ux) (공개) | 화면 흐름과 모양, 그렇게 설계한 이유와 조사 자료. 티켓 문서는 서비스 디렉토리에 둔다 |

화면 설계는 `WellGrove-ui-ux [Master Agent]`가 맡고, 확정된 화면의 구현은 챗봇 마스터가 맡는다(2026-12-31).

## 부서 레포 목록

| 부서 | 레포 | 공개 | 맡는 일 |
|---|---|---|---|
| 마케팅 | [WellGrove-marketing-planning](https://github.com/WellGrove/WellGrove-marketing-planning) | 공개 | 포지셔닝, 목표·지표, 채널 전략, 캠페인 계획과 결과 요약, 검토를 통과한 문구 |
| 마케팅 | WellGrove-marketing-sns | 비공개 | 게시글 초안, 게시 일정과 게시, 커뮤니티 운영, 사용자 모집 실무 |
| 마케팅 | WellGrove-marketing-design | 비공개 | 브랜드 아이덴티티, 시각물, 에셋 원본과 라이선스 관리 |

세 레포는 마케팅 마스터 하나가 맡는다. 결정 배경은 [T-12](https://github.com/WellGrove/WellGrove-workspace/issues/12), 규칙은 [`_marketing/공통 규칙.md`](<_marketing/공통 규칙.md>)에 있다.

## 티켓 목록

| 번호 | 티켓 | 카테고리 | 상세 과업 | 상태 |
|---|---|---|---|---|
| [T-22](https://github.com/WellGrove/WellGrove-workspace/issues/22) | [[구조 설계] 디자인 ops 구축 - 디자인 시스템과 변경 티켓 발행](<_common/[T-22] [구조 설계] 디자인 ops 구축 - 디자인 시스템과 변경 티켓 발행/situation&task.md>) | 운영 | 작업 환경 | 진행 중 |
| [T-21](https://github.com/WellGrove/WellGrove-workspace/issues/21) | [[기능 구현] WellGrove Core 첫 버전 - 구글 로그인과 회원 확인](<_core-system/[T-21] [기능 구현] WellGrove Core 첫 버전 - 구글 로그인과 회원 확인/situation&task.md>) | 프로덕트 | Builder (구현) | 진행 중 |
| [T-20](https://github.com/WellGrove/WellGrove-workspace/issues/20) | [[기능 구현] 챗봇 앱 첫 뼈대 - 로그인 왕복과 메인 페이지 입장](<chatbot/[T-20] [기능 구현] 챗봇 앱 첫 뼈대 - 로그인 왕복과 메인 페이지 입장/situation&task.md>) | 프로덕트 | Builder (구현) | 진행 중 |
| [T-19](https://github.com/WellGrove/WellGrove-workspace/issues/19) | [[화면 설계] 챗봇 핵심 흐름 - 로그인부터 대화까지](<chatbot/[T-19] [화면 설계] 챗봇 핵심 흐름 - 로그인부터 대화까지/situation&task.md>) | 프로덕트 | UI/UX | 진행 중 |
| [T-18](https://github.com/WellGrove/WellGrove-workspace/issues/18) | [[구조 설계] WellGrove Core 첫 범위 - 로그인 도구와 챗봇 연결 방식](<_core-system/[T-18] [구조 설계] WellGrove Core 첫 범위 - 로그인 도구와 챗봇 연결 방식/situation&task.md>) | 프로덕트 | Builder (구현) | 완료 |
| [T-17](https://github.com/WellGrove/WellGrove-workspace/issues/17) | [[구조 설계] 세컨드 브레인 구축 - Obsidian과 비공개 레포 동기화](<_common/[T-17] [구조 설계] 세컨드 브레인 구축 - Obsidian과 비공개 레포 동기화/situation&task.md>) | 운영 | 작업 환경 | 완료 |
| [T-16](https://github.com/WellGrove/WellGrove-workspace/issues/16) | [[기획] 서비스 마케팅 가이드 - 학습용 가이드북](<_marketing/[T-16] [기획] 서비스 마케팅 가이드 - 학습용 가이드북/situation&task.md>) | 마케팅 | 포지셔닝·메시지, SNS 업로드, 사용자 모집 | 진행 중 |
| [T-15](https://github.com/WellGrove/WellGrove-workspace/issues/15) | [[리서치] AI 비서 MUSE 조사 - 우리 서비스 활용 방법](<_marketing/[T-15] [리서치] AI 비서 MUSE 조사 - 우리 서비스 활용 방법/situation&task.md>) | 마케팅 | SNS 업로드 | 진행 중 |
| [T-14](https://github.com/WellGrove/WellGrove-workspace/issues/14) | [[디자인] 챗봇 서비스 브랜드 톤 - 말투·색·분위기 후보](<_marketing/[T-14] [디자인] 챗봇 서비스 브랜드 톤 - 말투·색·분위기 후보/situation&task.md>) | 마케팅 | 포지셔닝·메시지 | 완료 |
| [T-13](https://github.com/WellGrove/WellGrove-workspace/issues/13) | [[디자인] WellGrove 브랜드 - 메인 로고 후보](<_marketing/[T-13] [디자인] WellGrove 브랜드 - 메인 로고 후보/situation&task.md>) | 마케팅 | 포지셔닝·메시지 | 완료 |
| [T-12](https://github.com/WellGrove/WellGrove-workspace/issues/12) | [[구조 설계] 마케팅 부서 개설 - 레포 구성과 운영 규칙](<_common/[T-12] [구조 설계] 마케팅 부서 개설 - 레포 구성과 운영 규칙/situation&task.md>) | 운영 | 작업 환경 | 완료 |
| [T-11](https://github.com/WellGrove/WellGrove-workspace/issues/11) | [[기획] MVP 초기 기획 - 이어받기·기억 중심 첫 출시 범위](<_common/[T-11] [기획] MVP 초기 기획 - 이어받기·기억 중심 첫 출시 범위/situation&task.md>) | 프로덕트 | 기획 | 완료 |
| [T-10](https://github.com/WellGrove/WellGrove-workspace/issues/10) | [[리서치] 해결할 문제 선정 - AI 챗봇 멘탈 케어 니즈와 벤치마킹](<_common/[T-10] [리서치] 해결할 문제 선정 - AI 챗봇 멘탈 케어 니즈와 벤치마킹/situation&task.md>) | 리서치 | 고객 니즈 시장 조사, 벤치마킹 서비스 분석 | 완료 |
| [T-9](https://github.com/WellGrove/WellGrove-workspace/issues/9) | [[기획] AI 멘탈 케어 챗봇 전제 - 간판 문구와 의료 경계](<_common/[T-9] [기획] AI 멘탈 케어 챗봇 전제 - 간판 문구와 의료 경계/situation&task.md>) | 프로덕트 | 기획 | 완료 |
| [T-8](https://github.com/WellGrove/WellGrove-workspace/issues/8) | [[리서치] AI 멘탈 케어 첫 사용자 - 확보 방식과 의료 경계](<_common/[T-8] [리서치] AI 멘탈 케어 첫 사용자 - 확보 방식과 의료 경계/situation&task.md>) | 리서치 | 고객 니즈 시장 조사 | 완료 |
| [T-7](https://github.com/WellGrove/WellGrove-workspace/issues/7) | [[오류 조사] AI 작업 방식 - 사이드바 3-Depth 표시 확인](<_common/[T-7] [오류 조사] AI 작업 방식 - 사이드바 3-Depth 표시 확인/situation&task.md>) | 운영 | 작업 환경 | 완료 |
| [T-6](https://github.com/WellGrove/WellGrove-workspace/issues/6) | [[구조 설계] 이슈 작성 방식 - 본문 양식과 라벨·필드 규칙](<_common/[T-6] [구조 설계] 이슈 작성 방식 - 본문 양식과 라벨·필드 규칙/situation&task.md>) | 운영 | 작업 환경 | 완료 |
| [T-5](https://github.com/WellGrove/WellGrove-workspace/issues/5) | [[리서치] 해결할 문제 선정 - 분야 미정 시장 니즈와 벤치마킹](<_common/[T-5] [리서치] 해결할 문제 선정 - 분야 미정 시장 니즈와 벤치마킹/situation&task.md>) | 리서치 | 고객 니즈 시장 조사, 벤치마킹 서비스 분석 | 중단 |
| [T-4](https://github.com/WellGrove/WellGrove-workspace/issues/4) | [[리서치] 웰니스 분야 탐색 - 분야별 시장 신호 비교](<_common/[T-4] [리서치] 웰니스 분야 탐색 - 분야별 시장 신호 비교/situation&task.md>) | 리서치 | 고객 니즈 시장 조사 | 완료 |
| [T-3](https://github.com/WellGrove/WellGrove-workspace/issues/3) | [[구조 설계] AI 작업 방식 - 3-Depth 에이전트 구조 도입](<_common/[T-3] [구조 설계] AI 작업 방식 - 3-Depth 에이전트 구조 도입/situation&task.md>) | 운영 | 작업 환경 | 완료 |
| [T-2](https://github.com/WellGrove/WellGrove-workspace/issues/2) | [[구조 설계] 문서 저장소 분리 - workspace 레포와 서비스 레포](<_common/[T-2] [구조 설계] 문서 저장소 분리 - workspace 레포와 서비스 레포/situation&task.md>) | 운영 | 작업 환경 | 완료 |
| [T-1](https://github.com/WellGrove/WellGrove-workspace/issues/1) | [[방향 설정] 프로젝트 방향성 선언 - 문제 정의 우선과 MVP 출시 원칙](<_common/[T-1] [방향 설정] 프로젝트 방향성 선언 - 문제 정의 우선과 MVP 출시 원칙/situation&task.md>) | 전략 | 사업 기획 | 완료 |
