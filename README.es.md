[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Registra, revive y analiza tus partidas de Pokémon TCG Live (PTCGL). Sin pasos extra: instala Tracker e inicia sesión, y el registro de cada partida se guarda y se sube automáticamente, para que lo revises turno a turno en PTCGL Replayer. Gratis para Windows y macOS.

## Descarga

| SO | Descarga |
|---|---|
| Windows | **[Microsoft Store (recomendado)](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [Descargar el .exe](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple Silicon (M1 o posterior)](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Mac Intel](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store (recomendado)**: Firmada por Microsoft, así que los antivirus rara vez avisan. Las actualizaciones llegan solas.
>
> ¿No sabes qué Mac tienes? Menú Apple → «Acerca de este Mac». «Apple M1/M2/M3…» es Apple Silicon; «Intel» es Intel.

Las versiones anteriores y las notas de versión están en [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases).

## ⚠️ El único ajuste de PTCGL que debes cambiar

Para que tus repeticiones se analicen bien, pon este ajuste en **OFF** en PTCGL. Con él desactivado, Tracker y Replayer pueden leer tus registros de combate.

1. Abre los ajustes de PTCGL (SETTINGS).
2. Busca la sección «BATTLE LOG SETTINGS».
3. **Desmarca «HIDE CARD IDS FROM EXPORT»** (OFF).

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

Si el registro no incluye los ID de las cartas, las repeticiones no pueden mostrar las imágenes y las subidas fallan.

> Si no se guardan los registros, activa **WINDOWED** en `VIDEO OPTIONS`. Puedes jugar a PTCGL en cualquier idioma compatible.

## Instalación

### Windows

1. **Microsoft Store**: abre la [página de la Store](https://apps.microsoft.com/detail/9NJ267DKPGZ0) y haz clic en «Obtener».
2. **.exe**: descarga `PTCGL Tracker.exe`, ponlo en cualquier carpeta y ejecútalo. No requiere instalación.
3. Tracker está en marcha cuando su icono aparece en la bandeja del sistema.

> El .exe y la versión de la Store no pueden ejecutarse a la vez. Para pasar a la versión de la Store, cierra el .exe y desactiva antes «Iniciar al arrancar» en su menú. La configuración, la sesión y los registros guardados se conservan.

### macOS

1. Descarga el zip adecuado para tu Mac (Apple Silicon o Intel).
2. Descomprímelo y mueve `PTCGL Tracker.app` a la carpeta Aplicaciones.
3. La primera vez, haz clic derecho en la app y elige «Abrir».
4. Permite PTCGL Tracker en Ajustes del Sistema → Privacidad y seguridad → **Grabación de pantalla** y **Accesibilidad**, y luego cierra y vuelve a abrir Tracker.

## Cómo se usa

1. Inicia PTCGL Tracker (se queda en la bandeja del sistema / barra de menús).
2. Juega una partida en PTCGL.
3. En la pantalla de resultados, Tracker pulsa «BATTLE LOG» automáticamente.
4. El registro de combate se guarda en `~/PTCGLLogs/`.

## Qué puedes hacer

- **Repeticiones e historial** — inicia sesión con una cuenta de PTCG Tools y tus registros se suben a [PTCGL Replayer](https://replay.ptcgtools.com), donde puedes revisar las partidas turno a turno. Las victorias/derrotas por mazo y por temporada se cuentan solas.
- **Panel** — ábrelo desde el menú para ver tus últimas partidas, estadísticas, la gráfica de tu puntuación, la clasificación entre usuarios de Tracker y los torneos.
- **HUD del mazo** — exporta un mazo de PTCGL a Tracker con un clic y ve su lista de cartas en una ventana pequeña junto al juego.
- **Torneos** — busca e inscríbete en torneos de [PTCGL Tournament](https://tournament.ptcgtools.com). El día del torneo recibirás avisos de mesas y plazos; los registros de tus mesas se envían solos.
- **Muestra tu mazo en directo** — con la extensión de Twitch «PTCGL Deck Viewer», los espectadores pueden ver el mazo que usas.

## Actualizaciones

- **Versión de Microsoft Store**: las actualizaciones llegan por la Store. Si sale una versión nueva mientras Tracker está abierto, aparece «Actualizar» en el menú y en el panel.
- **.exe / macOS**: aparece un aviso cuando sale una versión nueva. Actualiza desde el menú.
- Si sale una actualización obligatoria, Tracker pausa solo las subidas hasta que actualices. Los registros se siguen guardando y se envían después. Las subidas no se pausan el día de un torneo en el que participas.

## Guía, términos y privacidad

- [Guía](https://tracker.ptcgtools.com/guide)
- [Términos del servicio](https://tracker.ptcgtools.com/terms)
- [Política de privacidad](https://tracker.ptcgtools.com/privacy)

## Requisitos

- Windows 10 / 11
- macOS 12 o posterior

## Idiomas compatibles

- App: 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- Registros de combate: todos los idiomas de PTCGL (English / Español / Français / Deutsch / Italiano / Português)

## Apps hermanas

- [PTCGL Replayer](https://replay.ptcgtools.com) — Revisa tus partidas turno a turno y consulta tu porcentaje de victorias.
- [PTCGL Tournament](https://tournament.ptcgtools.com) — Busca y participa en torneos online de PTCGL.
- [PokeVPN](https://pokevpn.com) — Una VPN pensada para Pokémon TCG Live.

## Comentarios

Informa de errores o sugerencias en [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues), en «Comentarios / Reportar error» del menú o por correo (ptcgtools@gmail.com).

## Licencia

MIT License

---

<sub>PTCGL Tracker es una herramienta no oficial hecha por fans y no está afiliada, respaldada ni patrocinada por The Pokémon Company, Nintendo, Creatures Inc. ni GAME FREAK inc. Pokémon y los nombres relacionados son marcas de sus respectivos propietarios.</sub>
