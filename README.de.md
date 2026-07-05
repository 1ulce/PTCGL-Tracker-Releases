[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Ein Tool, das die nach Kämpfen in Pokémon Trading Card Game Live (PTCGL) angezeigten Kampf-Logs automatisch speichert – mit einem integrierten Dashboard zum Verfolgen deiner Sieg-/Niederlage-Statistiken und Decks.

## Neu in 3.0.0

- 🌍 **Funktioniert in jeder Sprache** — Zuvor nur auf Englisch, funktioniert der Tracker jetzt in jeder von PTCGL unterstützten Sprache (English, Español, Français, Deutsch, Italiano, Português), und PTCGL Replayer analysiert Logs jetzt ebenfalls in jeder Sprache. Du musst dein Spiel nicht mehr auf Englisch umstellen.
- 📊 **Neues Dashboard** — Ein eigenes Fenster, um deine lokalen Sieg-/Niederlage-Statistiken einzusehen, dich bei deinem PTCGTools-Konto anzumelden und dein Deck mit einem Klick zu exportieren.
- 🍎 **Native macOS-Builds** — Separate, code-signierte Builds für Apple-Silicon- und Intel-Macs.

## Download

[Neueste Version herunterladen](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest)

| OS | Datei |
|---|---|
| Windows | `PTCGL Tracker.exe` |
| macOS (Apple Silicon) | `PTCGL.Tracker.app.zip` |
| macOS (Intel) | `PTCGL.Tracker.app.x86_64.zip` |

> Nicht sicher, welchen Mac du hast? Klicke auf das Apple-Menü → „Über diesen Mac". „Apple M1/M2/M3…" bedeutet Apple Silicon; „Intel" bedeutet Intel.

## Installation

### Windows

1. `PTCGL Tracker.exe` herunterladen
2. In einen beliebigen Ordner legen und ausführen
3. Die Installation ist abgeschlossen, wenn das Symbol im System-Tray erscheint

### macOS

1. Die zu deinem Mac passende Zip-Datei herunterladen (Apple Silicon oder Intel)
2. Entpacken und `PTCGL Tracker.app` in den Programme-Ordner verschieben
3. Beim ersten Start mit Rechtsklick → „Öffnen" ausführen

## ⚠️ PTCGL-Einstellungen (Wichtig)

Damit die Kampf-Log-Erfassung korrekt funktioniert, nimm bitte die folgenden Einstellungen in PTCGL vor.

![PTCGL-Einstellungen](ptcgl-settings.png)

### 1. Fenstermodus aktivieren
`VIDEO OPTIONS` → **„WINDOWED" anhaken**

Erforderlich, damit der Tracker auf Log-Dateien zugreifen kann.

### 2. Karten-IDs anzeigen
`BATTLE LOG SETTINGS` → **Haken bei „HIDE CARD IDS FROM EXPORT" entfernen**

Ohne Karten-IDs werden keine Kartenbilder in den Logs angezeigt.

> 💡 **Sprache:** Seit 3.0.0 kannst du in jeder von PTCGL unterstützten Sprache spielen – du musst sie nicht mehr auf Englisch einstellen.

## Verwendung

1. PTCGL Tracker starten (läuft im System-Tray)
2. Einen Kampf in PTCGL beenden
3. Der „BATTLE LOG"-Knopf auf dem Ergebnisbildschirm wird automatisch geklickt
4. Kampf-Logs werden automatisch in `~/PTCGLLogs/` gespeichert

## Dashboard

Öffne das Dashboard über das Tray-Menü, um:

- 📊 Deine lokalen Sieg-/Niederlage-Statistiken zu verfolgen
- 🔑 Dich bei deinem PTCGTools-Konto anzumelden
- 📤 Dein Deck mit einem Klick exportieren

## Cloud-Upload
Erstelle ein Konto bei PTCGTools und melde dich an, um deine Kampf-Logs und Decks auf der [PTCGL Replayer-Website](https://replay.ptcgtools.com) zu verwalten.

## Automatische Aktualisierung

Wenn eine neue Version veröffentlicht wird, erscheint beim Start der App eine Benachrichtigung.
Du kannst einfach über das Tray-Menü aktualisieren.

## Unterstützte Sprachen

🇯🇵 日本語 | 🇺🇸 English | 🇨🇳 简体中文 | 🇫🇷 Français | 🇩🇪 Deutsch | 🇮🇩 Bahasa Indonesia | 🇮🇹 Italiano | 🇰🇷 한국어 | 🇧🇷 Português | 🇪🇸 Español | 🇹🇭 ภาษาไทย

## Systemanforderungen

- Windows 10/11
- macOS 12+

## Lizenz

MIT License

## Probleme melden

Bitte melde Fehler und Wünsche über [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues).
