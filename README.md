[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

A tool that automatically saves battle logs displayed after matches in Pokémon Trading Card Game Live (PTCGL), with a built-in dashboard for tracking your win/loss stats and decks.

## What's New in 3.0.0

- 🌍 **Works in any language** — Previously English-only, the tracker now works in every language PTCGL supports (English, Español, Français, Deutsch, Italiano, Português), and PTCGL Replayer now analyzes logs in any language too. You no longer need to switch your game to English.
- 📊 **New Dashboard** — A dedicated window to view your local win/loss stats, log in to your PTCGTools account, and export your deck with one click.
- 🍎 **Native macOS builds** — Separate, code-signed builds for Apple Silicon and Intel Macs.

## Download

[Download the latest version](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest)

| OS | File |
|---|---|
| Windows | `PTCGL Tracker.exe` |
| macOS (Apple Silicon) | `PTCGL.Tracker.app.zip` |
| macOS (Intel) | `PTCGL.Tracker.app.x86_64.zip` |

> Not sure which Mac you have? Click the Apple menu → "About This Mac". "Apple M1/M2/M3…" means Apple Silicon; "Intel" means Intel.

## Installation

### Windows

1. Download `PTCGL Tracker.exe`
2. Place it in any folder and run it
3. Setup is complete when the icon appears in the system tray

### macOS

1. Download the zip that matches your Mac (Apple Silicon or Intel)
2. Extract it and move `PTCGL Tracker.app` to the Applications folder
3. On first launch, right-click → "Open" to run it

## ⚠️ PTCGL Settings (Important)

To make battle log capture work correctly, please configure the following settings in PTCGL.

![PTCGL Settings](ptcgl-settings.png)

### 1. Enable Window Mode
`VIDEO OPTIONS` → **Check "WINDOWED"**

Required for the tracker to access log files.

### 2. Show Card IDs
`BATTLE LOG SETTINGS` → **Uncheck "HIDE CARD IDS FROM EXPORT"**

Card images will not display in logs without card IDs.

> 💡 **Language:** As of 3.0.0, you can play in any language PTCGL supports — you no longer need to set it to English.

## Usage

1. Launch PTCGL Tracker (it runs in the system tray)
2. Finish a battle in PTCGL
3. The "BATTLE LOG" button on the result screen is automatically clicked
4. Battle logs are saved automatically to `~/PTCGLLogs/`

## Dashboard

Open the dashboard from the tray menu to:

- 📊 Track your local win/loss stats
- 🔑 Log in to your PTCGTools account
- 📤 Export your deck with one click

## Cloud Upload
Create an account on PTCGTools and log in to manage your battle logs and decks on the [PTCGL Replayer website](https://replay.ptcgtools.com).

## Auto Update

When a new version is released, a notification will appear at app launch.
You can easily update from the tray menu.

## Supported Languages

🇯🇵 日本語 | 🇺🇸 English | 🇨🇳 简体中文 | 🇫🇷 Français | 🇩🇪 Deutsch | 🇮🇩 Bahasa Indonesia | 🇮🇹 Italiano | 🇰🇷 한국어 | 🇧🇷 Português | 🇪🇸 Español | 🇹🇭 ภาษาไทย

## System Requirements

- Windows 10/11
- macOS 12+

## License

MIT License

## Report Issues

Please report bugs and requests via [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues).
