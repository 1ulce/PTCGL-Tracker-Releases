[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

포켓몬 카드 게임 라이브(PTCGL)의 대전 후 표시되는 배틀 로그를 자동으로 저장하고, 승패 통계와 덱을 추적할 수 있는 대시보드를 내장한 도구입니다.

## 3.0.0의 새로운 기능

- 🌍 **모든 언어 지원** — 이전에는 영어 전용이었지만, 이제 트래커는 PTCGL이 지원하는 모든 언어(English, Español, Français, Deutsch, Italiano, Português)에서 작동하며, PTCGL Replayer도 모든 언어의 로그를 분석합니다. 더 이상 게임을 영어로 전환할 필요가 없습니다.
- 📊 **새로운 대시보드** — 로컬 승패 통계를 확인하고, PTCGTools 계정에 로그인하며, 클릭 한 번으로 덱을 내보낼 수 있는 전용 창입니다.
- 🍎 **네이티브 macOS 빌드** — Apple Silicon과 Intel Mac용으로 각각 코드 서명된 별도 빌드를 제공합니다.

## 다운로드

[최신 버전 다운로드](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest)

| OS | 파일 |
|---|---|
| Windows | `PTCGL Tracker.exe` |
| macOS (Apple Silicon) | `PTCGL.Tracker.app.zip` |
| macOS (Intel) | `PTCGL.Tracker.app.x86_64.zip` |

> 어떤 Mac을 사용하는지 잘 모르시나요? Apple 메뉴 → "이 Mac에 관하여"를 클릭하세요. "Apple M1/M2/M3…"이면 Apple Silicon, "Intel"이면 Intel입니다.

## 설치 방법

### Windows

1. `PTCGL Tracker.exe` 다운로드
2. 임의의 폴더에 배치하고 실행
3. 시스템 트레이에 아이콘이 표시되면 설치 완료

### macOS

1. 사용하는 Mac에 맞는 zip(Apple Silicon 또는 Intel) 다운로드
2. 압축 해제 후 `PTCGL Tracker.app`을 응용 프로그램 폴더로 이동
3. 첫 실행 시 우클릭 → "열기"로 실행

## ⚠️ PTCGL 설정 (중요)

배틀 로그 캡처가 올바르게 작동하도록 PTCGL에서 다음 설정을 구성하십시오.

![PTCGL 설정](ptcgl-settings.png)

### 1. 창 모드 활성화
`VIDEO OPTIONS` → **"WINDOWED" 체크**

트래커가 로그 파일에 접근하기 위해 필수입니다.

### 2. 카드 ID 표시
`BATTLE LOG SETTINGS` → **"HIDE CARD IDS FROM EXPORT" 체크 해제**

카드 ID가 없으면 로그에 카드 이미지가 표시되지 않습니다.

> 💡 **언어:** 3.0.0부터는 PTCGL이 지원하는 모든 언어로 플레이할 수 있습니다. 더 이상 영어로 설정할 필요가 없습니다.

## 사용 방법

1. PTCGL Tracker 실행 (시스템 트레이에 상주)
2. PTCGL에서 배틀 종료
3. 결과 화면의 "BATTLE LOG" 버튼이 자동으로 클릭됨
4. 배틀 로그가 `~/PTCGLLogs/`에 자동 저장됨

## 대시보드

트레이 메뉴에서 대시보드를 열어 다음을 할 수 있습니다:

- 📊 로컬 승패 통계 추적
- 🔑 PTCGTools 계정에 로그인
- 📤 클릭 한 번으로 덱 내보내기

## 클라우드 업로드
PTCGTools에 계정을 만들고 로그인하면 [PTCGL Replayer 웹사이트](https://replay.ptcgtools.com)에서 대전 로그와 덱을 관리할 수 있습니다.

## 자동 업데이트

새 버전이 출시되면 앱 실행 시 알림이 표시됩니다.
트레이 메뉴에서 간단히 업데이트할 수 있습니다.

## 지원 언어

🇯🇵 日本語 | 🇺🇸 English | 🇨🇳 简体中文 | 🇫🇷 Français | 🇩🇪 Deutsch | 🇮🇩 Bahasa Indonesia | 🇮🇹 Italiano | 🇰🇷 한국어 | 🇧🇷 Português | 🇪🇸 Español | 🇹🇭 ภาษาไทย

## 시스템 요구 사항

- Windows 10/11
- macOS 12+

## 라이선스

MIT License

## 문제 신고

버그 및 요청은 [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues)에서 부탁드립니다.
