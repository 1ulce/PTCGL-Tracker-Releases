[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

포켓몬 카드 게임 라이브(PTCGL)의 대전을 기록·재생·분석하세요. 번거로운 조작은 필요 없습니다. Tracker를 설치하고 로그인하면 대전이 끝날 때마다 배틀 로그를 자동으로 저장·업로드하고, PTCGL Replayer에서 턴별로 돌아볼 수 있습니다. Windows / macOS 지원, 무료입니다.

## 다운로드

| OS | 다운로드 |
|---|---|
| Windows | **[Microsoft Store (추천)](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [.exe 직접 다운로드](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple 실리콘 (M1 이후)](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Intel Mac](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store (추천)**: Microsoft의 서명이 있어 백신 프로그램에서 경고가 잘 뜨지 않습니다. 업데이트도 자동으로 받습니다.
>
> 어떤 Mac인지 모르겠다면 Apple 메뉴 → '이 Mac에 관하여'를 확인하세요. 'Apple M1/M2/M3…'이면 Apple 실리콘, 'Intel'이면 Intel입니다.

이전 버전과 변경 내역은 [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases)에서 볼 수 있습니다.

## ⚠️ PTCGL 배틀 로그 설정 (이것만은 꼭)

리플레이를 제대로 분석하려면 PTCGL에서 다음 설정을 **OFF**로 해 주세요. 이것만 OFF로 되어 있으면 Tracker와 Replayer가 배틀 로그를 읽을 수 있습니다.

1. PTCGL 설정 화면(SETTINGS)을 엽니다.
2. 'BATTLE LOG SETTINGS' 항목을 찾습니다.
3. **'HIDE CARD IDS FROM EXPORT' 체크를 해제합니다** (OFF).

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

로그에 카드 번호가 없으면 리플레이에서 카드 이미지를 표시할 수 없고 업로드도 실패합니다.

> 로그가 저장되지 않으면 `VIDEO OPTIONS`의 **WINDOWED**를 켜 주세요. PTCGL은 어떤 언어로 플레이해도 됩니다.

## 설치 방법

### Windows

1. **Microsoft Store**: [스토어 페이지](https://apps.microsoft.com/detail/9NJ267DKPGZ0)에서 '받기'를 누릅니다.
2. **.exe**: `PTCGL Tracker.exe`를 다운로드해 원하는 폴더에 두고 실행합니다. 설치 과정은 없습니다.
3. 시스템 트레이에 아이콘이 나타나면 실행된 것입니다.

> .exe 버전과 스토어 버전은 동시에 실행할 수 없습니다. 스토어 버전으로 바꿀 때는 .exe 버전을 종료하고, 트레이 메뉴의 '시작 시 자동 실행'을 먼저 끄세요. 설정·로그인·저장한 로그는 그대로 이어집니다.

### macOS

1. 사용하는 Mac에 맞는 zip(Apple 실리콘용 / Intel용)을 다운로드합니다.
2. 압축을 풀고 `PTCGL Tracker.app`을 응용 프로그램 폴더로 옮깁니다.
3. 처음 실행할 때는 앱을 오른쪽 클릭해 '열기'를 선택합니다.
4. 시스템 설정 → 개인정보 보호 및 보안의 **화면 기록**과 **손쉬운 사용**에서 PTCGL Tracker를 허용한 뒤, Tracker를 종료하고 다시 실행합니다.

## 사용 방법

1. PTCGL Tracker를 실행합니다(시스템 트레이 / 메뉴 막대에 상주합니다).
2. PTCGL에서 대전합니다.
3. 결과 화면에서 Tracker가 'BATTLE LOG'를 자동으로 누릅니다.
4. 배틀 로그가 `~/PTCGLLogs/`에 자동으로 저장됩니다.

## 할 수 있는 일

- **리플레이와 승패 기록** — PTCG Tools 계정으로 로그인하면 로그가 [PTCGL Replayer](https://replay.ptcgtools.com)에 자동으로 업로드되어 대전을 턴별로 돌아볼 수 있습니다. 덱별·시즌별 승패도 자동으로 집계됩니다.
- **대시보드** — 트레이 메뉴에서 열면 최근 대전, 승패 집계, 레이팅 그래프, Tracker 사용자 간 레이팅 랭킹, 대회를 한곳에서 볼 수 있습니다.
- **덱 HUD** — PTCGL의 덱을 클릭 한 번으로 Tracker에 내보내고, 게임 옆 작은 창에서 카드 목록을 볼 수 있습니다.
- **대회 참가** — [PTCGL Tournament](https://tournament.ptcgtools.com)의 대회를 찾아 신청할 수 있습니다. 대회 당일에는 테이블 배정과 마감을 알려 주고, 테이블의 대전 로그도 자동으로 보냅니다.
- **방송에 덱 표시** — Twitch 확장 'PTCGL Deck Viewer'와 연동하면 시청자가 지금 쓰는 덱을 볼 수 있습니다.

## 업데이트

- **Microsoft Store 버전**: 업데이트는 스토어를 통해 받습니다. Tracker 실행 중에 새 버전이 나오면 트레이 메뉴와 대시보드에 '업데이트'가 표시됩니다.
- **.exe / macOS 버전**: 새 버전이 나오면 알림이 표시됩니다. 트레이 메뉴에서 업데이트할 수 있습니다.
- 필수 업데이트가 나오면 업데이트할 때까지 업로드만 멈춥니다. 배틀 로그 저장은 계속되며, 업데이트 후 한꺼번에 보냅니다. 참가 중인 대회 당일에는 멈추지 않습니다.

## 사용 방법·이용 약관·개인정보 처리방침

- [사용 방법](https://tracker.ptcgtools.com/guide)
- [이용 약관](https://tracker.ptcgtools.com/terms)
- [개인정보 처리방침](https://tracker.ptcgtools.com/privacy)

## 동작 환경

- Windows 10 / 11
- macOS 12 이상

## 지원 언어

- 앱: 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- 배틀 로그: PTCGL이 지원하는 모든 언어(English / Español / Français / Deutsch / Italiano / Português)

## 자매 앱

- [PTCGL Replayer](https://replay.ptcgtools.com) — 대전을 턴별로 돌아보고 승률을 확인할 수 있습니다.
- [PTCGL Tournament](https://tournament.ptcgtools.com) — PTCGL 온라인 대회를 찾아 참가할 수 있습니다.
- [PokeVPN](https://pokevpn.com) — 포켓몬 카드 게임 라이브를 위한 VPN입니다.

## 문의·요청

버그나 요청은 [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues), 트레이 메뉴의 '피드백 / 버그 신고', 또는 이메일(ptcgtools@gmail.com)로 알려 주세요.

## 라이선스

MIT License

---

<sub>PTCGL Tracker는 비공식 팬메이드 도구이며, The Pokémon Company, Nintendo, Creatures Inc., GAME FREAK inc. 및 그 계열사와 아무런 관련이 없습니다. Pokémon 및 관련 명칭은 각 권리자의 상표입니다.</sub>
