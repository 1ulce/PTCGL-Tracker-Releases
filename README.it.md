[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Registra, rivedi e analizza le tue partite di Pokémon TCG Live (PTCGL). Nessun passaggio in più: installa Tracker ed effettua l'accesso, e il registro di ogni partita viene salvato e caricato automaticamente, così puoi rivederlo turno per turno su PTCGL Replayer. Gratuito per Windows e macOS.

## Download

| OS | Download |
|---|---|
| Windows | **[Microsoft Store (consigliato)](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [Scarica il .exe](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple Silicon (M1 o successivi)](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Mac Intel](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store (consigliato)**: Firmata da Microsoft, quindi gli antivirus raramente la segnalano. Gli aggiornamenti arrivano in automatico.
>
> Non sai quale Mac hai? Menu Apple → «Informazioni su questo Mac». «Apple M1/M2/M3…» indica Apple Silicon; «Intel» indica Intel.

Versioni precedenti e note di rilascio sono su [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases).

## ⚠️ L'unica impostazione di PTCGL da cambiare

Perché i replay vengano analizzati correttamente, imposta questa opzione su **OFF** in PTCGL. Una volta disattivata, Tracker e Replayer possono leggere i tuoi registri di battaglia.

1. Apri le impostazioni di PTCGL (SETTINGS).
2. Trova la sezione «BATTLE LOG SETTINGS».
3. **Deseleziona «HIDE CARD IDS FROM EXPORT»** (OFF).

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

Se il registro non contiene gli ID delle carte, i replay non possono mostrare le immagini e i caricamenti falliscono.

> Se i registri non vengono salvati, attiva **WINDOWED** in `VIDEO OPTIONS`. Puoi giocare a PTCGL in qualsiasi lingua supportata.

## Installazione

### Windows

1. **Microsoft Store**: apri la [pagina dello Store](https://apps.microsoft.com/detail/9NJ267DKPGZ0) e fai clic su «Ottieni».
2. **.exe**: scarica `PTCGL Tracker.exe`, mettilo in una cartella qualsiasi ed eseguilo. Non serve installazione.
3. Tracker è avviato quando la sua icona compare nell'area di notifica.

> Il .exe e la versione Store non possono essere eseguiti insieme. Per passare alla versione Store, chiudi il .exe e disattiva prima «Avvia all'avvio» nel suo menu. Impostazioni, accesso e registri salvati vengono mantenuti.

### macOS

1. Scarica lo zip adatto al tuo Mac (Apple Silicon o Intel).
2. Estrailo e sposta `PTCGL Tracker.app` nella cartella Applicazioni.
3. La prima volta, fai clic destro sull'app e scegli «Apri».
4. Consenti PTCGL Tracker in Impostazioni di Sistema → Privacy e sicurezza → **Registrazione schermo** e **Accessibilità**, poi chiudi e riavvia Tracker.

## Come si usa

1. Avvia PTCGL Tracker (resta nell'area di notifica / nella barra dei menu).
2. Gioca una partita in PTCGL.
3. Nella schermata dei risultati, Tracker fa clic automaticamente su «BATTLE LOG».
4. Il registro di battaglia viene salvato in `~/PTCGLLogs/`.

## Funzionalità

- **Replay e statistiche** — accedi con un account PTCG Tools e i tuoi registri vengono caricati su [PTCGL Replayer](https://replay.ptcgtools.com), dove puoi rivedere le partite turno per turno. Vittorie/sconfitte per mazzo e per stagione vengono contate automaticamente.
- **Dashboard** — aprila dal menu per vedere le ultime partite, le statistiche, il grafico del punteggio, la classifica tra gli utenti di Tracker e i tornei.
- **HUD del mazzo** — esporta un mazzo da PTCGL a Tracker con un clic e vedi l'elenco delle carte in una piccola finestra accanto al gioco.
- **Tornei** — trova e iscriviti ai tornei di [PTCGL Tournament](https://tournament.ptcgtools.com). Il giorno del torneo ricevi notifiche su assegnazione dei tavoli e scadenze; i registri dei tuoi tavoli vengono inviati automaticamente.
- **Mostra il mazzo in live** — con l'estensione Twitch «PTCGL Deck Viewer», gli spettatori possono vedere il mazzo che stai usando.

## Aggiornamenti

- **Versione Microsoft Store**: gli aggiornamenti arrivano dallo Store. Se esce una nuova versione mentre Tracker è in esecuzione, «Aggiorna» compare nel menu e nella dashboard.
- **.exe / macOS**: quando esce una nuova versione compare un avviso. Aggiorna dal menu.
- In caso di aggiornamento obbligatorio, Tracker sospende solo i caricamenti finché non aggiorni. I registri continuano a essere salvati e vengono inviati dopo l'aggiornamento. I caricamenti non vengono sospesi nel giorno di un torneo a cui partecipi.

## Guida, termini e privacy

- [Guida](https://tracker.ptcgtools.com/guide)
- [Termini di servizio](https://tracker.ptcgtools.com/terms)
- [Informativa sulla privacy](https://tracker.ptcgtools.com/privacy)

## Requisiti

- Windows 10 / 11
- macOS 12 o successivi

## Lingue supportate

- App: 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- Registri di battaglia: tutte le lingue di PTCGL (English / Español / Français / Deutsch / Italiano / Português)

## App sorelle

- [PTCGL Replayer](https://replay.ptcgtools.com) — Rivedi le partite turno per turno e controlla la percentuale di vittorie.
- [PTCGL Tournament](https://tournament.ptcgtools.com) — Trova e partecipa a tornei online di PTCGL.
- [PokeVPN](https://pokevpn.com) — Una VPN pensata per Pokémon TCG Live.

## Segnalazioni

Segnala bug o richieste tramite [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues), «Feedback / Segnala bug» nel menu o via e-mail (ptcgtools@gmail.com).

## Licenza

MIT License

---

<sub>PTCGL Tracker è uno strumento non ufficiale creato dai fan e non è affiliato, approvato o sponsorizzato da The Pokémon Company, Nintendo, Creatures Inc. o GAME FREAK inc. Pokémon e i nomi correlati sono marchi dei rispettivi proprietari.</sub>
