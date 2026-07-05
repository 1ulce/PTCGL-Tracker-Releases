[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Una herramienta que guarda automáticamente los registros de batalla mostrados después de las partidas en Pokémon Trading Card Game Live (PTCGL), con un panel integrado para hacer seguimiento de tus estadísticas de victorias/derrotas y tus mazos.

## Novedades en 3.0.0

- 🌍 **Funciona en cualquier idioma** — Antes solo disponible en inglés, el tracker ahora funciona en todos los idiomas que admite PTCGL (English, Español, Français, Deutsch, Italiano, Português), y PTCGL Replayer ahora también analiza los registros en cualquier idioma. Ya no necesitas cambiar tu juego a inglés.
- 📊 **Nuevo panel** — Una ventana dedicada para ver tus estadísticas locales de victorias/derrotas, iniciar sesión en tu cuenta de PTCGTools y exportar tu mazo con un clic.
- 🍎 **Compilaciones nativas para macOS** — Compilaciones separadas y firmadas para Macs con Apple Silicon e Intel.

## Descarga

[Descargar la última versión](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest)

| SO | Archivo |
|---|---|
| Windows | `PTCGL Tracker.exe` |
| macOS (Apple Silicon) | `PTCGL.Tracker.app.zip` |
| macOS (Intel) | `PTCGL.Tracker.app.x86_64.zip` |

> ¿No sabes qué Mac tienes? Haz clic en el menú Apple → «Acerca de este Mac». «Apple M1/M2/M3…» significa Apple Silicon; «Intel» significa Intel.

## Instalación

### Windows

1. Descarga `PTCGL Tracker.exe`
2. Colócalo en cualquier carpeta y ejecútalo
3. La instalación se completa cuando el icono aparece en la bandeja del sistema

### macOS

1. Descarga el zip que corresponda a tu Mac (Apple Silicon o Intel)
2. Extráelo y mueve `PTCGL Tracker.app` a la carpeta Aplicaciones
3. En el primer inicio, haz clic derecho → «Abrir» para ejecutarlo

## ⚠️ Configuración de PTCGL (Importante)

Para que la captura de registros de batalla funcione correctamente, configura los siguientes ajustes en PTCGL.

![Configuración de PTCGL](ptcgl-settings.png)

### 1. Habilitar modo ventana
`VIDEO OPTIONS` → **Marcar «WINDOWED»**

Necesario para que el tracker acceda a los archivos de registro.

### 2. Mostrar IDs de cartas
`BATTLE LOG SETTINGS` → **Desmarcar «HIDE CARD IDS FROM EXPORT»**

Sin los IDs de las cartas, las imágenes de las cartas no se mostrarán en los registros.

> 💡 **Idioma:** A partir de la versión 3.0.0, puedes jugar en cualquier idioma que admita PTCGL: ya no necesitas configurarlo en inglés.

## Uso

1. Inicia PTCGL Tracker (se ejecuta en la bandeja del sistema)
2. Termina una batalla en PTCGL
3. El botón «BATTLE LOG» de la pantalla de resultado se hace clic automáticamente
4. Los registros de batalla se guardan automáticamente en `~/PTCGLLogs/`

## Panel

Abre el panel desde el menú de la bandeja para:

- 📊 Hacer seguimiento de tus estadísticas locales de victorias/derrotas
- 🔑 Iniciar sesión en tu cuenta de PTCGTools
- 📤 Exportar tu mazo con un clic

## Subida a la nube
Crea una cuenta en PTCGTools e inicia sesión para gestionar tus registros de batalla y mazos en el [sitio de PTCGL Replayer](https://replay.ptcgtools.com).

## Actualización automática

Cuando se lance una nueva versión, aparecerá una notificación al iniciar la app.
Puedes actualizar fácilmente desde el menú de la bandeja.

## Idiomas compatibles

🇯🇵 日本語 | 🇺🇸 English | 🇨🇳 简体中文 | 🇫🇷 Français | 🇩🇪 Deutsch | 🇮🇩 Bahasa Indonesia | 🇮🇹 Italiano | 🇰🇷 한국어 | 🇧🇷 Português | 🇪🇸 Español | 🇹🇭 ภาษาไทย

## Requisitos del sistema

- Windows 10/11
- macOS 12+

## Licencia

MIT License

## Reportar problemas

Por favor, reporta errores y solicitudes a través de [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues).
