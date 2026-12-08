[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Zeichnen Sie Ihre Matches in Pokémon TCG Live (PTCGL) auf, spielen Sie sie ab und analysieren Sie sie. Ohne zusätzliche Schritte: Tracker installieren und anmelden, und das Kampfprotokoll jedes Matches wird automatisch gespeichert und hochgeladen, sodass Sie es auf PTCGL Replayer Zug für Zug ansehen können. Kostenlos für Windows und macOS.

## Download

| OS | Download |
|---|---|
| Windows | **[Microsoft Store (empfohlen)](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [.exe herunterladen](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple Silicon (M1 oder neuer)](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Intel-Mac](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store (empfohlen)**: Von Microsoft signiert, daher schlagen Virenscanner selten an. Updates kommen automatisch.
>
> Unsicher, welchen Mac Sie haben? Apple-Menü → „Über diesen Mac“. „Apple M1/M2/M3…“ bedeutet Apple Silicon, „Intel“ bedeutet Intel.

Ältere Versionen und Versionshinweise finden Sie unter [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases).

## ⚠️ Die eine PTCGL-Einstellung, die Sie ändern müssen

Damit Ihre Replays richtig ausgewertet werden, schalten Sie diese Einstellung in PTCGL **AUS**. Danach können Tracker und Replayer Ihre Kampfprotokolle lesen.

1. Öffnen Sie die PTCGL-Einstellungen (SETTINGS).
2. Suchen Sie den Bereich „BATTLE LOG SETTINGS“.
3. **Entfernen Sie den Haken bei „HIDE CARD IDS FROM EXPORT“** (AUS).

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

Ohne Karten-IDs im Protokoll können Replays keine Kartenbilder zeigen und Uploads schlagen fehl.

> Werden keine Logs gespeichert, aktivieren Sie **WINDOWED** unter `VIDEO OPTIONS`. Sie können PTCGL in jeder unterstützten Sprache spielen.

## Installation

### Windows

1. **Microsoft Store**: Öffnen Sie die [Store-Seite](https://apps.microsoft.com/detail/9NJ267DKPGZ0) und klicken Sie auf „Herunterladen“.
2. **.exe**: Laden Sie `PTCGL Tracker.exe` herunter, legen Sie sie in einen beliebigen Ordner und starten Sie sie. Keine Installation nötig.
3. Tracker läuft, sobald sein Symbol im Infobereich der Taskleiste erscheint.

> Die .exe und die Store-Version können nicht gleichzeitig laufen. Beenden Sie vor dem Wechsel zur Store-Version die .exe und schalten Sie in deren Menü „Beim Start ausführen“ aus. Einstellungen, Anmeldung und gespeicherte Logs bleiben erhalten.

### macOS

1. Laden Sie das passende zip für Ihren Mac herunter (Apple Silicon oder Intel).
2. Entpacken Sie es und verschieben Sie `PTCGL Tracker.app` in den Programme-Ordner.
3. Beim ersten Mal mit Rechtsklick auf die App „Öffnen“ wählen.
4. Erlauben Sie PTCGL Tracker unter Systemeinstellungen → Datenschutz & Sicherheit → **Bildschirmaufnahme** und **Bedienungshilfen**, beenden Sie Tracker und starten Sie es neu.

## Verwendung

1. Starten Sie PTCGL Tracker (er bleibt im Infobereich / in der Menüleiste).
2. Spielen Sie ein Match in PTCGL.
3. Auf dem Ergebnisbildschirm klickt Tracker automatisch auf „BATTLE LOG“.
4. Das Kampfprotokoll wird in `~/PTCGLLogs/` gespeichert.

## Funktionen

- **Replays und Statistiken** — melden Sie sich mit einem PTCG-Tools-Konto an, und Ihre Logs werden zu [PTCGL Replayer](https://replay.ptcgtools.com) hochgeladen, wo Sie Matches Zug für Zug ansehen können. Siege/Niederlagen pro Deck und Saison werden automatisch gezählt.
- **Dashboard** — über das Menü öffnen: letzte Matches, Statistiken, Wertungsverlauf, die Rangliste unter Tracker-Nutzern und Turniere.
- **Deck-HUD** — exportieren Sie ein Deck aus PTCGL mit einem Klick zu Tracker und sehen Sie die Kartenliste in einem kleinen Fenster neben dem Spiel.
- **Turniere** — finden Sie Turniere auf [PTCGL Tournament](https://tournament.ptcgtools.com) und melden Sie sich an. Am Turniertag werden Sie über Tischzuteilungen und Fristen benachrichtigt; die Logs Ihrer Tische werden automatisch gesendet.
- **Deck im Stream zeigen** — mit der Twitch-Erweiterung „PTCGL Deck Viewer“ können Zuschauer Ihr aktuelles Deck ansehen.

## Updates

- **Microsoft-Store-Version**: Updates kommen über den Store. Erscheint eine neue Version, während Tracker läuft, wird „Aktualisieren“ im Menü und im Dashboard angezeigt.
- **.exe / macOS**: Bei einer neuen Version erscheint ein Hinweis. Aktualisieren Sie über das Menü.
- Bei einem erforderlichen Update pausiert Tracker nur die Uploads, bis Sie aktualisieren. Kampfprotokolle werden weiter gespeichert und danach gesendet. Am Tag eines Turniers, an dem Sie teilnehmen, werden Uploads nicht pausiert.

## Anleitung, Bedingungen und Datenschutz

- [Anleitung](https://tracker.ptcgtools.com/guide)
- [Nutzungsbedingungen](https://tracker.ptcgtools.com/terms)
- [Datenschutzerklärung](https://tracker.ptcgtools.com/privacy)

## Systemanforderungen

- Windows 10 / 11
- macOS 12 oder neuer

## Unterstützte Sprachen

- App: 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- Kampfprotokolle: alle Sprachen von PTCGL (English / Español / Français / Deutsch / Italiano / Português)

## Schwester-Apps

- [PTCGL Replayer](https://replay.ptcgtools.com) — Matches Zug für Zug ansehen und die Siegquote prüfen.
- [PTCGL Tournament](https://tournament.ptcgtools.com) — Online-Turniere für PTCGL finden und mitspielen.
- [PokeVPN](https://pokevpn.com) — Ein VPN für Pokémon TCG Live.

## Feedback

Fehler und Wünsche bitte über [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues), „Feedback / Fehler melden“ im Menü oder per E-Mail (ptcgtools@gmail.com).

## Lizenz

MIT License

---

<sub>PTCGL Tracker ist ein inoffizielles, von Fans erstelltes Tool und steht in keiner Verbindung zu The Pokémon Company, Nintendo, Creatures Inc. oder GAME FREAK inc. und wird von diesen weder unterstützt noch gesponsert. Pokémon und zugehörige Namen sind Marken ihrer jeweiligen Inhaber.</sub>
