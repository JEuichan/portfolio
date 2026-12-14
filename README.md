# 정의찬 포트폴리오

부산대학교 정보컴퓨터공학부 3학년입니다. 데스크톱 컴패니언 게임 animalbar를 3인 팀에서 기획·PM으로 만들고 있고, Claude Code와 Codex 같은 생성형 AI 도구를 개발 전 과정에 씁니다.

- 포트폴리오 사이트: https://jeuichan.github.io/
- GitHub: https://github.com/JEuichan

| 프로젝트 | 기간 | 역할 | 링크 |
|---|---|---|---|
| [animalbar](#1-animalbar) | 2026.08 ~ 진행 중 | 3인 팀 기획·PM (개발·아트 병행) | [Steam](https://store.steampowered.com/app/5494790/AnimalBar/) · [animal-bar.com](https://animal-bar.com/) · [배포 저장소](https://github.com/daeungchan/animalbar-releases) · [작업 기록](docs/animalbar.md) |
| [파운드리머 인턴십 로봇 조작 화면](#2-파운드리머-인턴십--자율-픽-앤-플레이스-로봇-조작-화면) | 2026.10 ~ 11 | 사용자용 웹 UI 담당 | [코드](https://github.com/todtras/desk-cleanup-robot/tree/ui/screen/dev/app/static) · [작업 정리](docs/foundreamer-intern-web-ui.md) |
| [PokeDesk](#3-pokedesk) | 2026.09 ~ 개발 중 | macOS 지원 담당 (중간 합류) | [저장소](https://github.com/anjihong/PokeDesk) · [작업 기록](docs/pokedesk.md) |
| [Manta](#4-manta) | 2026.12 ~ 개발 중 | 1인 개발 (설계·결정, 구현은 AI 도구) | 비공개 · [작업 기록](docs/manta.md) |

---

## 1. animalbar

**데스크탑에서 함께 사는 픽셀 동물 목장.** 화면 맨 아래(독·작업표시줄 바로 위)에 동물들이 살고, 사용자가 평소처럼 타이핑하고 클릭할 때마다 재화가 떨어지면 동물이 걸어가 주워 모읍니다. 모은 재화로 알을 부화시키고 동물을 수집·합성하고 배경을 해금합니다.

- AI/SW 마에스트로(과학기술정보통신부 주관) 연수 과정에서 꾸린 3인 팀 프로젝트
- macOS · Windows, Unity 6 · C#
- 2026.09.16 ~ 10.15 GitHub 공개 릴리스 v0.1.1 → v0.1.11, Steam 데모 버전 출시
- 동물 48종, 스킬 7종, 배경 6종

### 역할

**기획·PM**
- MVP 범위 설정. 동물은 수면·대기·이동 세 상태만 두고 48종, 배경 6종으로 잘라 데모까지 갔습니다.
- 테스터 피드백을 묶어 v0.1.5에 반영하고, 게임 안에서 바로 피드백을 보내는 기능(v0.1.6)을 넣었습니다.
- 게임 에셋을 AI로 생성하는 파이프라인을 2.5D → 3D → 2D 순으로 세 번 시도한 뒤 구매로 전환하는 결정을 했습니다.

**개발**
- Windows 데스크톱 컴패니언 지원(투명 오버레이, Win+D·작업표시줄 대응), 배경 시스템, 재화 강화, 도감 개편, 영어 지원(v0.1.4), 90초 입력이 없으면 동물이 잠드는 수면 상태

**아트**
- 48종 수면 스프라이트를 Codex로 1차 생성한 뒤 원본 프레임 픽셀을 고치는 방식으로 다시 만들었습니다. 정글·판타지 배경도 다시 만들었습니다.

### 기술 (팀 공동)

| 구분 | 내용 |
|---|---|
| 엔진·언어 | Unity 6 (6000.5), C#, URP, Input System |
| 네이티브 | macOS 플러그인(Objective-C++, 투명·클릭 통과 오버레이, App Nap 억제), Windows 레이어드 창 |
| 백엔드·배포 | Supabase, AWS S3, Steam Cloud, GitHub Actions(macOS 서명·공증) |
| AI | Claude, Codex, Unity MCP, 이미지 생성 기반 픽셀 에셋 파이프라인 |

서명·공증 워크플로, Steam Cloud, Unity Analytics는 다른 팀원이 맡았습니다.

### 링크

- 누가 무엇을 왜 했는지(시간순, 팀원 작업 구분): [docs/animalbar.md](docs/animalbar.md)
- 웹 데모: https://animal-bar.com/ (브라우저에서 키를 누르면 재화가 떨어지고 동물이 주워 갑니다)
- Steam 스토어 페이지: https://store.steampowered.com/app/5494790/AnimalBar/
- 다운로드·릴리스 노트: https://github.com/daeungchan/animalbar-releases/releases
- 자세한 설명(문제 정의, 테스터 피드백 반영, 릴리스 기록): https://jeuichan.github.io/#projects

소스 저장소는 팀 정책상 비공개라서 README·릴리스·이슈가 있는 공개 배포 저장소를 연결합니다.

---

## 2. 파운드리머 인턴십 — 자율 픽 앤 플레이스 로봇 조작 화면

2026년 2학기 기업참여형 인턴십(파운드리머, 2026.09.18 ~ 12.04). 로봇팔 SO-101이 책상 위 물건(사무용품 5종 + 공장 부품 3종)을 집어 수거함에 넣는 시스템에서, **로봇을 모르는 사용자가 노트북·휴대폰 브라우저에서 실시간 영상을 보며 정리 시작·일시정지·중지·비상정지·설정을 하는 조작 화면**을 맡았습니다. 인턴은 비대면으로 참여했고, 웹 UI는 동료 인턴 한 명과 분담했습니다. 그 밖에 YOLO 학습용 데이터 라벨링에 참여했습니다.

![자율 픽 앤 플레이스 시스템 대시보드 (가짜 로봇으로 실행한 화면)](assets/foundreamer-dashboard.jpg)

### 만든 것

- 프레임워크·빌드·CDN·외부 폰트 없이 정적 HTML·CSS·JS 7개 파일 약 3,050줄. 로봇 노트북이 오프라인일 수 있어 FastAPI 서버가 그대로 내보냅니다.
- 서버와는 `/api/...`, `/video/...`로만 통신. 로봇 코드 내부에 의존하지 않아 가짜 로봇 → 실제 로봇 교체에도 화면 수정이 없었습니다.
- 실시간 영상 2개 위에 인식 결과를 HTML 박스로 덧그리기, 상태별 버튼 활성 규칙을 표(`STATES`) 한 곳에서 관리, "요청 보냄"과 "실제로 멈춤"을 구분해 표시, 폴링 2회 연속 실패로 끊김 판정, 설정 드로어, 키보드·휴대폰 대응
- 로봇 없이 개발: 녹화 영상으로 로봇을 흉내 내는 가짜 로봇 위에서 만들고, 9주차(11/27)에 팀장이 실제 로봇과 통합

### 과정

- 10/30 역할 배정, 서버 API 분석 → 11/9 메인·설정 화면 1차 → 11/13 디자인 시스템 적용, 수정 요청 반영 → 11/20 노트북 기준 한 화면 대시보드로 재배치 → 11/23 실제 사용 시나리오 2차 점검 → 11/26 최종본 전달
- 팀 규칙에 따라 서버 쪽 파일은 직접 고치지 않고 요청 10건을 문서로 남겼습니다.
- Claude Code로 화면을 만들고 Codex에게 실제 사용자 입장에서 8개 시나리오를 점검시킨 뒤 제가 검토·조정했습니다.

### 링크

- 코드: https://github.com/todtras/desk-cleanup-robot/tree/ui/screen/dev/app/static
- 작업 정리 문서(시간순 작업, 기능, API 계약, 디자인 기준, 검증, 도구): [docs/foundreamer-intern-web-ui.md](docs/foundreamer-intern-web-ui.md)
- 설계 설명·서버 요청 목록: [README_UI.md](https://github.com/todtras/desk-cleanup-robot/blob/ui/screen/dev/app/static/README_UI.md) · 사용 시나리오 점검 기록: [UX_REVIEW.md](https://github.com/todtras/desk-cleanup-robot/blob/ui/screen/dev/app/static/UX_REVIEW.md)

---

## 3. PokeDesk

투명 오버레이 창에서 포켓몬을 키우는 팬게임 데스크톱 펫. 다른 사람이 만들던 Windows 전용 WPF 프로젝트에 2026.09.22 중간 합류해 **macOS 지원**을 맡았습니다. 현황과 선택지(Avalonia 전환 / 로직 분리)를 이슈로 정리한 뒤 Avalonia 11 · .NET 10으로 전환했고, main에 들어오는 기능(알 등급, 이로치, 진화 연출)을 하나씩 이식하고 있습니다.

- 저장소: https://github.com/anjihong/PokeDesk · 작업 브랜치: [window_dev](https://github.com/anjihong/PokeDesk/tree/window_dev)
- 누가 무엇을 왜 했는지: [docs/pokedesk.md](docs/pokedesk.md)

---

## 4. Manta

폰과 데스크톱을 AI 에이전트로 조작하는 오픈소스 TypeScript 모노레포. 폰 제어 에이전트 앱, Claude Code를 돌리는 Android 터미널 앱, 세션 간 협업을 하는 데스크톱 앱으로 이루어져 있습니다. 1인 프로젝트로, 설계 문서의 [결정]은 제가, [제안]과 구현은 Claude Code·Codex가 맡는 방식으로 2026.12.03부터 만들고 있습니다. 저장소는 아직 비공개입니다.

- 무엇을 왜 만들었는지(시간순, 결정 근거): [docs/manta.md](docs/manta.md)

---

## 그 외

- [PNU-TECHWEEK-260930](https://github.com/JEuichan/PNU-TECHWEEK-260930): 부산대학교 TECH WEEK 해커톤(2026.09, 3등). Webots 시뮬레이터 위 자율주행 로봇 Search & Rescue, 팀 작업
- [daily-assistant-langgraph](https://github.com/JEuichan/daily-assistant-langgraph): LangGraph ReAct 에이전트와 Streamlit 채팅 UI로 만든 일상 비서
- [PS](https://github.com/JEuichan/PS): 알고리즘 문제 풀이
