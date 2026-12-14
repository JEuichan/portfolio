# PokeDesk 작업 기록 — 누가 무엇을, 왜

> 면접관용 요약: 다른 사람이 만들던 Windows 전용 데스크톱 펫에 **중간 합류해 macOS 지원(Avalonia 전환)을 맡은** 기록입니다. 근거는 공개 저장소 [anjihong/PokeDesk](https://github.com/anjihong/PokeDesk)의 커밋과 이슈입니다.

| 항목 | 내용 |
|---|---|
| 프로젝트 | PokeDesk — 투명 오버레이 창에서 포켓몬을 키우는 팬게임 데스크톱 펫. 키·마우스 입력으로 경험치, 알 부화, 도감, 진화 |
| 팀 | anjihong(시작·메인 개발), hyunho03(알 등급·이로치), 나(JEuichan, macOS 지원) |
| 기간 | 2026.09.15 시작, 내 참여 2026.09.22 ~. 느긋하게 개발 중 |
| 내 역할 | macOS 지원 담당. WPF → Avalonia 11 · .NET 10 전환, 플랫폼별 전역 입력 후킹·권한, main 기능을 Avalonia 쪽으로 이식 |
| 스택 | C#, WPF(main) / Avalonia 11 · .NET 10 · SkiaSharp(macOS 브랜치) |
| 링크 | [저장소](https://github.com/anjihong/PokeDesk) · [작업 브랜치 window_dev](https://github.com/anjihong/PokeDesk/tree/window_dev) · [macOS 브랜치](https://github.com/anjihong/PokeDesk/tree/feat/11-macos-avalonia) · [이슈 #11 macOS 지원](https://github.com/anjihong/PokeDesk/issues/11) |

## 시간순 기록

| 날짜 | 누가 | 무엇 |
|---|---|---|
| 9/15~16 | anjihong | WPF로 초기 구현(파이리 투명 오버레이), 전 포켓몬 지원·세대별 선택·레벨, 알 부화·도감 실루엣, 스타팅 선택, 애니메이션 스프라이트 |
| 9/22 | hyunho03 | 알 등급별 보상(#6), 이로치 독립 수집(#7) |
| 9/22 | **나** | 합류. 이슈 #11 "macOS 지원" 작성: 현황(net9.0-windows, Win32 전역 훅, WPF GIF 디코딩)과 두 방향(A. Avalonia 전환 / B. UI 무관 로직 분리) 정리. **A 선택**. Windows·macOS 화면을 Avalonia UI로 통합, OS별 글자 렌더링·툴팁 윤곽선 통일, 양 플랫폼 화면 배치·픽셀 비교 테스트. main에는 경험치 툴팁, 레벨업 경험치 규칙(#10) |
| 9/23 | 나 | main의 알 등급·이로치 기능을 Avalonia에 적용. **UI 개선 적용 범위를 Avalonia 브랜치로 제한**(main 되돌림). 명세 문서 갱신 규칙을 프로젝트 지침에 추가 |
| 9/23~24 | anjihong | UI 디자인 초안(#9), 기능 명세 문서 |
| 9/28 | anjihong | 진화 시스템(#2), 이브이 8갈래, 수동 테스트 도구 |
| 9/28~29 | 나 | 진화·설정·일반/이로치 혼합 도감을 Avalonia에서 완성, 진화 연출과 발 기준 배치·크기 통일, 도감 닫기 시 원점 복귀, 캡처 테스트 보강, 종별 크기 조정, 버튼 호버 애니메이션 |
| 9/29 | hyunho03 | 이로치알 전용 이미지 |
| 10/7 | anjihong | 포켓로그식 진화 연출, 도감 전체 세대 탭(#9) |
| 10/7 | 나 | main 진화 연출 동기화와 Windows·macOS 호환성 보강, 참고 UI·픽셀 경계를 공통 화면에 반영 |

## 결정과 이유

| 결정 | 이유 |
|---|---|
| Avalonia 전환(A안) | WPF와 가장 비슷한 XAML이라 기존 화면 코드를 살릴 수 있고, 투명 창·항상 위를 지원하며, 코드베이스 하나로 Win/Mac을 유지할 수 있다. B안(로직만 분리, Mac 앱 별도)은 화면을 두 번 만들어야 했다 |
| main은 WPF 그대로, Avalonia는 브랜치 | 다른 팀원이 main에서 계속 기능을 넣고 있었다. 내 전환 작업이 main을 흔들지 않도록 브랜치에서 진행하고, main의 새 기능을 내가 가져와 이식하는 방향으로 정했다 |
| 픽셀 비교 테스트 | 두 OS에서 같은 화면이 나오는지 눈으로 매번 볼 수 없어서 캡처 비교를 테스트로 넣었다 |

## 배운 것

- 한 줄로 쓰면 "WPF를 Avalonia로 옮김"인데, 막상 해 보니 글자 렌더링, 툴팁 윤곽선, 창 크기 알림 타이밍처럼 고칠 것이 계속 나왔다. 결과물은 같은데 밑의 스택을 바꾸는 일이 제일 어려웠다.
- 남의 프로젝트에 중간 합류할 때는 먼저 현황과 선택지를 이슈로 적어 두고 시작하는 편이 팀원과 맞추기 쉬웠다.

## 한계

- macOS 브랜치는 main에 병합되지 않았다. main은 여전히 Windows 전용 WPF이고, Avalonia 쪽은 main 기능을 따라가며 이식 중이다.
