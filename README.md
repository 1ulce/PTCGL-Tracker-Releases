[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Record, replay and analyze your Pokémon TCG Live (PTCGL) matches. No extra steps: install Tracker and sign in, and every match's battle log is saved and uploaded automatically, so you can review it turn by turn on PTCGL Replayer. Free for Windows and macOS.

## Download

| OS | Download |
|---|---|
| Windows | **[Microsoft Store (recommended)](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [Download the .exe](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple Silicon (M1 or later)](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Intel Mac](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store (recommended)**: Signed by Microsoft, so antivirus software rarely warns about it. Updates arrive automatically.
>
> Not sure which Mac you have? Open Apple menu → “About This Mac”. “Apple M1/M2/M3…” means Apple Silicon; “Intel” means Intel.

Older versions and release notes are on [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases).

## ⚠️ The one PTCGL setting you must change

For your replays to be analyzed correctly, turn this setting **OFF** in PTCGL. Once it is off, Tracker and Replayer can read your battle logs.

1. Open the PTCGL settings (SETTINGS).
2. Find the “BATTLE LOG SETTINGS” section.
3. **Uncheck “HIDE CARD IDS FROM EXPORT”** (OFF).

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

If the log does not contain card IDs, replays cannot show card images and uploads fail.

> If logs are not saved, turn on **WINDOWED** in `VIDEO OPTIONS`. You can play PTCGL in any language it supports.

## Installation

### Windows

1. **Microsoft Store**: open the [Store page](https://apps.microsoft.com/detail/9NJ267DKPGZ0) and click “Get”.
2. **.exe**: download `PTCGL Tracker.exe`, put it in any folder and run it. No installer is needed.
3. Tracker is running when its icon appears in the system tray.

> The .exe and the Store version cannot run at the same time. When switching to the Store version, quit the .exe and turn off “Launch at startup” in its tray menu first. Settings, sign-in and saved logs carry over.

### macOS

1. Download the zip for your Mac (Apple Silicon or Intel).
2. Unzip it and move `PTCGL Tracker.app` to your Applications folder.
3. The first time, right-click the app and choose “Open”.
4. Allow PTCGL Tracker in System Settings → Privacy & Security → **Screen Recording** and **Accessibility**, then quit and restart Tracker.

## How to use

1. Start PTCGL Tracker (it stays in the system tray / menu bar).
2. Play a match in PTCGL.
3. On the result screen, Tracker clicks “BATTLE LOG” automatically.
4. The battle log is saved to `~/PTCGLLogs/`.

## What you can do

- **Replays and records** — sign in with a PTCG Tools account and your logs are uploaded to [PTCGL Replayer](https://replay.ptcgtools.com), where you can replay matches turn by turn. Win/loss by deck and by season is tallied automatically.
- **Dashboard** — open it from the tray menu to see recent matches, win/loss stats, your rating graph, the rating ranking among Tracker users and tournaments.
- **Deck HUD** — export a deck from PTCGL to Tracker with one click and see its card list in a small window next to the game.
- **Tournaments** — find and join [PTCGL Tournament](https://tournament.ptcgtools.com) events. On the day, get notified about table assignments and deadlines; your table logs are sent automatically.
- **Show your deck on stream** — with the “PTCGL Deck Viewer” Twitch extension, viewers can open the deck you are playing.

## Updates

- **Microsoft Store version**: updates arrive through the Store. If a new version comes out while Tracker is running, “Update” appears in the tray menu and the dashboard.
- **.exe / macOS**: a notice appears when a new version is released. Update from the tray menu.
- If a required update is released, Tracker pauses only the uploads until you update. Battle logs keep being saved and are sent after you update. Uploads are not paused on the day of a tournament you have joined.

## Guide, terms and privacy

- [Guide](https://tracker.ptcgtools.com/guide)
- [Terms of Service](https://tracker.ptcgtools.com/terms)
- [Privacy Policy](https://tracker.ptcgtools.com/privacy)

## Requirements

- Windows 10 / 11
- macOS 12 or later

## Supported languages

- App: 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- Battle logs: every language PTCGL supports (English / Español / Français / Deutsch / Italiano / Português)

## Sister apps

- [PTCGL Replayer](https://replay.ptcgtools.com) — Replay your matches turn by turn and review your win rate.
- [PTCGL Tournament](https://tournament.ptcgtools.com) — Find and join online PTCGL tournaments.
- [PokeVPN](https://pokevpn.com) — A VPN made for Pokémon TCG Live.

## Feedback

Report bugs or requests via [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues), “Feedback / Bug Report” in the tray menu, or email ptcgtools@gmail.com.

## License

MIT License

---

<sub>PTCGL Tracker is an unofficial fan-made tool and is not affiliated with, endorsed by, or sponsored by The Pokémon Company, Nintendo, Creatures Inc. or GAME FREAK inc. Pokémon and related names are trademarks of their respective owners.</sub>
