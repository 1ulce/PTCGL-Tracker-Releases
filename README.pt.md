[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Uma ferramenta que salva automaticamente os logs de batalha exibidos após as partidas no Pokémon Trading Card Game Live (PTCGL), com um painel integrado para acompanhar suas estatísticas de vitórias/derrotas e seus decks.

## Novidades da 3.0.0

- 🌍 **Funciona em qualquer idioma** — Antes disponível apenas em inglês, o tracker agora funciona em todos os idiomas suportados pelo PTCGL (English, Español, Français, Deutsch, Italiano, Português), e o PTCGL Replayer também analisa logs em qualquer idioma. Você não precisa mais mudar o jogo para inglês.
- 📊 **Novo Painel** — Uma janela dedicada para ver suas estatísticas locais de vitórias/derrotas, fazer login na sua conta PTCGTools e exportar seu deck com um clique.
- 🍎 **Builds nativos para macOS** — Builds separados e assinados para Macs com Apple Silicon e Intel.

## Download

[Baixar a versão mais recente](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest)

| SO | Arquivo |
|---|---|
| Windows | `PTCGL Tracker.exe` |
| macOS (Apple Silicon) | `PTCGL.Tracker.app.zip` |
| macOS (Intel) | `PTCGL.Tracker.app.x86_64.zip` |

> Não sabe qual Mac você tem? Clique no menu Apple → "Sobre este Mac". "Apple M1/M2/M3…" significa Apple Silicon; "Intel" significa Intel.

## Instalação

### Windows

1. Baixe `PTCGL Tracker.exe`
2. Coloque em qualquer pasta e execute
3. A instalação está completa quando o ícone aparece na bandeja do sistema

### macOS

1. Baixe o zip que corresponde ao seu Mac (Apple Silicon ou Intel)
2. Extraia e mova `PTCGL Tracker.app` para a pasta Aplicativos
3. Na primeira execução, clique com o botão direito → "Abrir" para executar

## ⚠️ Configurações do PTCGL (Importante)

Para que a captura dos logs de batalha funcione corretamente, configure as seguintes opções no PTCGL.

![Configurações do PTCGL](ptcgl-settings.png)

### 1. Ativar Modo Janela
`VIDEO OPTIONS` → **Marque "WINDOWED"**

Necessário para que o tracker acesse os arquivos de log.

### 2. Mostrar IDs das Cartas
`BATTLE LOG SETTINGS` → **Desmarque "HIDE CARD IDS FROM EXPORT"**

Sem os IDs das cartas, as imagens das cartas não serão exibidas nos logs.

> 💡 **Idioma:** A partir da 3.0.0, você pode jogar em qualquer idioma suportado pelo PTCGL — não é mais necessário defini-lo como inglês.

## Uso

1. Inicie o PTCGL Tracker (roda na bandeja do sistema)
2. Termine uma batalha no PTCGL
3. O botão "BATTLE LOG" na tela de resultado é clicado automaticamente
4. Os logs de batalha são salvos automaticamente em `~/PTCGLLogs/`

## Painel

Abra o painel pelo menu da bandeja para:

- 📊 Acompanhar suas estatísticas locais de vitórias/derrotas
- 🔑 Fazer login na sua conta PTCGTools
- 📤 Exportar seu deck com um clique

## Upload para a Nuvem
Crie uma conta no PTCGTools e faça login para gerenciar seus logs de batalha e decks no [site do PTCGL Replayer](https://replay.ptcgtools.com).

## Atualização Automática

Quando uma nova versão é lançada, uma notificação aparece ao iniciar o app.
Você pode atualizar facilmente pelo menu da bandeja.

## Idiomas Suportados

🇯🇵 日本語 | 🇺🇸 English | 🇨🇳 简体中文 | 🇫🇷 Français | 🇩🇪 Deutsch | 🇮🇩 Bahasa Indonesia | 🇮🇹 Italiano | 🇰🇷 한국어 | 🇧🇷 Português | 🇪🇸 Español | 🇹🇭 ภาษาไทย

## Requisitos do Sistema

- Windows 10/11
- macOS 12+

## Licença

MIT License

## Relatar Problemas

Reporte bugs e solicitações via [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues).
