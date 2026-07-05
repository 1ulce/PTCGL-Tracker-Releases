[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Uno strumento che salva automaticamente i log delle battaglie mostrati dopo le partite in Pokémon Trading Card Game Live (PTCGL), con una dashboard integrata per tenere traccia delle tue statistiche di vittorie/sconfitte e dei tuoi mazzi.

## Novità della 3.0.0

- 🌍 **Funziona in qualsiasi lingua** — In precedenza disponibile solo in inglese, il tracker ora funziona in ogni lingua supportata da PTCGL (English, Español, Français, Deutsch, Italiano, Português), e PTCGL Replayer ora analizza i log in qualsiasi lingua. Non è più necessario impostare il gioco in inglese.
- 📊 **Nuova Dashboard** — Una finestra dedicata per visualizzare le tue statistiche locali di vittorie/sconfitte, accedere al tuo account PTCGTools ed esportare il tuo mazzo con un clic.
- 🍎 **Build native per macOS** — Build separate e firmate per Mac con Apple Silicon e Intel.

## Download

[Scarica l'ultima versione](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest)

| OS | File |
|---|---|
| Windows | `PTCGL Tracker.exe` |
| macOS (Apple Silicon) | `PTCGL.Tracker.app.zip` |
| macOS (Intel) | `PTCGL.Tracker.app.x86_64.zip` |

> Non sai quale Mac possiedi? Fai clic sul menu Apple → «Informazioni su questo Mac». «Apple M1/M2/M3…» significa Apple Silicon; «Intel» significa Intel.

## Installazione

### Windows

1. Scarica `PTCGL Tracker.exe`
2. Posizionalo in una cartella qualsiasi ed eseguilo
3. L'installazione è completata quando l'icona appare nella tray di sistema

### macOS

1. Scarica lo zip corrispondente al tuo Mac (Apple Silicon o Intel)
2. Estrailo e sposta `PTCGL Tracker.app` nella cartella Applicazioni
3. Al primo avvio, fai clic destro → «Apri» per eseguirlo

## ⚠️ Impostazioni PTCGL (Importante)

Affinché l'acquisizione dei log delle battaglie funzioni correttamente, configura le seguenti impostazioni in PTCGL.

![Impostazioni PTCGL](ptcgl-settings.png)

### 1. Abilita la modalità finestra
`VIDEO OPTIONS` → **Spunta «WINDOWED»**

Necessario affinché il tracker possa accedere ai file di log.

### 2. Mostra gli ID delle carte
`BATTLE LOG SETTINGS` → **Togli la spunta da «HIDE CARD IDS FROM EXPORT»**

Senza gli ID delle carte, le immagini delle carte non verranno visualizzate nei log.

> 💡 **Lingua:** A partire dalla 3.0.0, puoi giocare in qualsiasi lingua supportata da PTCGL — non è più necessario impostarla su inglese.

## Uso

1. Avvia PTCGL Tracker (viene eseguito nella tray di sistema)
2. Termina una battaglia in PTCGL
3. Il pulsante «BATTLE LOG» nella schermata dei risultati viene cliccato automaticamente
4. I log delle battaglie vengono salvati automaticamente in `~/PTCGLLogs/`

## Dashboard

Apri la dashboard dal menu della tray per:

- 📊 Tenere traccia delle tue statistiche locali di vittorie/sconfitte
- 🔑 Accedere al tuo account PTCGTools
- 📤 Esporta il tuo mazzo con un clic

## Caricamento sul cloud
Crea un account su PTCGTools e accedi per gestire i tuoi log delle battaglie e mazzi sul [sito PTCGL Replayer](https://replay.ptcgtools.com).

## Aggiornamento automatico

Quando viene rilasciata una nuova versione, al lancio dell'app apparirà una notifica.
Puoi aggiornare facilmente dal menu della tray.

## Lingue supportate

🇯🇵 日本語 | 🇺🇸 English | 🇨🇳 简体中文 | 🇫🇷 Français | 🇩🇪 Deutsch | 🇮🇩 Bahasa Indonesia | 🇮🇹 Italiano | 🇰🇷 한국어 | 🇧🇷 Português | 🇪🇸 Español | 🇹🇭 ภาษาไทย

## Requisiti di sistema

- Windows 10/11
- macOS 12+

## Licenza

MIT License

## Segnalazione problemi

Segnala bug e richieste tramite [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues).
