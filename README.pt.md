[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Registre, reveja e analise suas partidas de Pokémon TCG Live (PTCGL). Sem passos extras: instale o Tracker e faça login, e o registro de cada partida é salvo e enviado automaticamente, para você rever turno a turno no PTCGL Replayer. Gratuito para Windows e macOS.

## Download

| SO | Download |
|---|---|
| Windows | **[Microsoft Store (recomendado)](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [Baixar o .exe](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple Silicon (M1 ou posterior)](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Mac Intel](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store (recomendado)**: Assinado pela Microsoft, por isso antivírus raramente reclamam. As atualizações chegam automaticamente.
>
> Não sabe qual é o seu Mac? Menu Apple → "Sobre Este Mac". "Apple M1/M2/M3…" é Apple Silicon; "Intel" é Intel.

Versões anteriores e notas de versão estão em [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases).

## ⚠️ A única configuração do PTCGL que você precisa mudar

Para que seus replays sejam analisados corretamente, deixe esta opção **DESLIGADA** no PTCGL. Com ela desligada, o Tracker e o Replayer conseguem ler seus registros de batalha.

1. Abra as configurações do PTCGL (SETTINGS).
2. Encontre a seção "BATTLE LOG SETTINGS".
3. **Desmarque "HIDE CARD IDS FROM EXPORT"** (OFF).

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

Se o registro não tiver os IDs das cartas, os replays não mostram as imagens e os envios falham.

> Se os registros não forem salvos, ative **WINDOWED** em `VIDEO OPTIONS`. Você pode jogar PTCGL em qualquer idioma suportado.

## Instalação

### Windows

1. **Microsoft Store**: abra a [página da Store](https://apps.microsoft.com/detail/9NJ267DKPGZ0) e clique em "Obter".
2. **.exe**: baixe `PTCGL Tracker.exe`, coloque em qualquer pasta e execute. Não precisa instalar.
3. O Tracker está em execução quando o ícone aparece na bandeja do sistema.

> O .exe e a versão da Store não podem rodar ao mesmo tempo. Ao mudar para a versão da Store, feche o .exe e desative antes "Iniciar com o sistema" no menu dele. Configurações, login e registros salvos são mantidos.

### macOS

1. Baixe o zip adequado ao seu Mac (Apple Silicon ou Intel).
2. Descompacte e mova `PTCGL Tracker.app` para a pasta Aplicativos.
3. Na primeira vez, clique com o botão direito no app e escolha "Abrir".
4. Permita o PTCGL Tracker em Ajustes do Sistema → Privacidade e Segurança → **Gravação de Tela** e **Acessibilidade**, depois feche e abra o Tracker de novo.

## Como usar

1. Inicie o PTCGL Tracker (ele fica na bandeja do sistema / barra de menus).
2. Jogue uma partida no PTCGL.
3. Na tela de resultados, o Tracker clica automaticamente em "BATTLE LOG".
4. O registro de batalha é salvo em `~/PTCGLLogs/`.

## O que você pode fazer

- **Replays e histórico** — entre com uma conta PTCG Tools e seus registros são enviados ao [PTCGL Replayer](https://replay.ptcgtools.com), onde você revê as partidas turno a turno. Vitórias/derrotas por deck e por temporada são contadas automaticamente.
- **Painel** — abra pelo menu para ver partidas recentes, estatísticas, o gráfico da sua pontuação, o ranking entre usuários do Tracker e torneios.
- **HUD do deck** — exporte um deck do PTCGL para o Tracker com um clique e veja a lista de cartas em uma pequena janela ao lado do jogo.
- **Torneios** — encontre e participe dos torneios do [PTCGL Tournament](https://tournament.ptcgtools.com). No dia, você é avisado sobre mesas e prazos; os registros das suas mesas são enviados automaticamente.
- **Mostrar o deck na live** — com a extensão da Twitch "PTCGL Deck Viewer", os espectadores podem ver o deck que você está usando.

## Atualizações

- **Versão da Microsoft Store**: as atualizações chegam pela Store. Se sair uma nova versão enquanto o Tracker está aberto, "Atualizar" aparece no menu e no painel.
- **.exe / macOS**: um aviso aparece quando sai uma nova versão. Atualize pelo menu.
- Se houver uma atualização obrigatória, o Tracker pausa apenas os envios até você atualizar. Os registros continuam sendo salvos e são enviados depois. Os envios não são pausados no dia de um torneio em que você está inscrito.

## Guia, termos e privacidade

- [Guia](https://tracker.ptcgtools.com/guide)
- [Termos de Serviço](https://tracker.ptcgtools.com/terms)
- [Política de Privacidade](https://tracker.ptcgtools.com/privacy)

## Requisitos

- Windows 10 / 11
- macOS 12 ou posterior

## Idiomas suportados

- App: 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- Registros de batalha: todos os idiomas do PTCGL (English / Español / Français / Deutsch / Italiano / Português)

## Apps irmãos

- [PTCGL Replayer](https://replay.ptcgtools.com) — Reveja partidas turno a turno e acompanhe sua taxa de vitórias.
- [PTCGL Tournament](https://tournament.ptcgtools.com) — Encontre e participe de torneios online de PTCGL.
- [PokeVPN](https://pokevpn.com) — Uma VPN feita para Pokémon TCG Live.

## Feedback

Relate bugs ou pedidos em [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues), em "Feedback / Relatar bug" no menu ou por e-mail (ptcgtools@gmail.com).

## Licença

MIT License

---

<sub>O PTCGL Tracker é uma ferramenta não oficial feita por fãs e não é afiliado, endossado ou patrocinado pela The Pokémon Company, Nintendo, Creatures Inc. ou GAME FREAK inc. Pokémon e nomes relacionados são marcas de seus respectivos donos.</sub>
