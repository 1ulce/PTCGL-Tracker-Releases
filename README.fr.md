[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

Enregistrez, revoyez et analysez vos matchs de Pokémon TCG Live (PTCGL). Aucune étape en plus : installez Tracker et connectez-vous, et le journal de chaque match est enregistré et envoyé automatiquement, pour le revoir tour par tour sur PTCGL Replayer. Gratuit, pour Windows et macOS.

## Téléchargement

| OS | Téléchargement |
|---|---|
| Windows | **[Microsoft Store (recommandé)](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [Télécharger le .exe](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple Silicon (M1 ou plus récent)](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Mac Intel](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store (recommandé)**: Signée par Microsoft, elle déclenche rarement les antivirus. Les mises à jour arrivent automatiquement.
>
> Vous ne savez pas quel Mac vous avez ? Menu Apple → « À propos de ce Mac ». « Apple M1/M2/M3… » = Apple Silicon ; « Intel » = Intel.

Les anciennes versions et les notes de version sont sur [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases).

## ⚠️ Le seul réglage de PTCGL à modifier

Pour que vos replays soient analysés correctement, mettez ce réglage sur **OFF** dans PTCGL. Une fois désactivé, Tracker et Replayer peuvent lire vos journaux de combat.

1. Ouvrez les réglages de PTCGL (SETTINGS).
2. Trouvez la section « BATTLE LOG SETTINGS ».
3. **Décochez « HIDE CARD IDS FROM EXPORT »** (OFF).

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

Sans identifiants de cartes dans le journal, les replays ne peuvent pas afficher les images et les envois échouent.

> Si les journaux ne sont pas enregistrés, activez **WINDOWED** dans `VIDEO OPTIONS`. Vous pouvez jouer à PTCGL dans n'importe quelle langue prise en charge.

## Installation

### Windows

1. **Microsoft Store** : ouvrez la [page du Store](https://apps.microsoft.com/detail/9NJ267DKPGZ0) et cliquez sur « Obtenir ».
2. **.exe** : téléchargez `PTCGL Tracker.exe`, placez-le dans un dossier et lancez-le. Aucune installation n'est nécessaire.
3. Tracker est lancé lorsque son icône apparaît dans la zone de notification.

> Le .exe et la version Store ne peuvent pas fonctionner en même temps. Pour passer à la version Store, quittez le .exe et désactivez d'abord « Lancer au démarrage » dans son menu. Les paramètres, la connexion et les journaux enregistrés sont conservés.

### macOS

1. Téléchargez le zip correspondant à votre Mac (Apple Silicon ou Intel).
2. Décompressez-le et déplacez `PTCGL Tracker.app` dans le dossier Applications.
3. La première fois, faites un clic droit sur l'app et choisissez « Ouvrir ».
4. Autorisez PTCGL Tracker dans Réglages Système → Confidentialité et sécurité → **Enregistrement de l'écran** et **Accessibilité**, puis quittez et relancez Tracker.

## Utilisation

1. Lancez PTCGL Tracker (il reste dans la zone de notification / la barre des menus).
2. Jouez un match dans PTCGL.
3. Sur l'écran de résultats, Tracker clique automatiquement sur « BATTLE LOG ».
4. Le journal de combat est enregistré dans `~/PTCGLLogs/`.

## Fonctionnalités

- **Replays et historique** — connectez-vous avec un compte PTCG Tools et vos journaux sont envoyés sur [PTCGL Replayer](https://replay.ptcgtools.com), où vous pouvez revoir vos matchs tour par tour. Les victoires/défaites par deck et par saison sont comptées automatiquement.
- **Tableau de bord** — ouvrez-le depuis le menu pour voir vos derniers matchs, vos statistiques, la courbe de votre classement, le classement entre utilisateurs de Tracker et les tournois.
- **HUD de deck** — exportez un deck de PTCGL vers Tracker en un clic et affichez sa liste de cartes dans une petite fenêtre à côté du jeu.
- **Tournois** — trouvez et rejoignez les tournois [PTCGL Tournament](https://tournament.ptcgtools.com). Le jour J, vous êtes averti des attributions de tables et des échéances ; les journaux de vos tables sont envoyés automatiquement.
- **Montrer son deck en stream** — avec l'extension Twitch « PTCGL Deck Viewer », les spectateurs peuvent voir le deck que vous jouez.

## Mises à jour

- **Version Microsoft Store** : les mises à jour arrivent par le Store. Si une nouvelle version sort pendant que Tracker tourne, « Mise à jour » apparaît dans le menu et le tableau de bord.
- **.exe / macOS** : une notification s'affiche à la sortie d'une nouvelle version. Mettez à jour depuis le menu.
- En cas de mise à jour obligatoire, Tracker suspend uniquement les envois jusqu'à la mise à jour. Les journaux continuent d'être enregistrés et sont envoyés ensuite. Les envois ne sont pas suspendus le jour d'un tournoi auquel vous participez.

## Guide, conditions et confidentialité

- [Guide](https://tracker.ptcgtools.com/guide)
- [Conditions d'utilisation](https://tracker.ptcgtools.com/terms)
- [Politique de confidentialité](https://tracker.ptcgtools.com/privacy)

## Configuration requise

- Windows 10 / 11
- macOS 12 ou plus récent

## Langues prises en charge

- Application : 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- Journaux de combat : toutes les langues de PTCGL (English / Español / Français / Deutsch / Italiano / Português)

## Applications sœurs

- [PTCGL Replayer](https://replay.ptcgtools.com) — Revoyez vos matchs tour par tour et suivez votre taux de victoire.
- [PTCGL Tournament](https://tournament.ptcgtools.com) — Trouvez et rejoignez des tournois PTCGL en ligne.
- [PokeVPN](https://pokevpn.com) — Un VPN conçu pour Pokémon TCG Live.

## Retours

Signalez bugs et suggestions via [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues), « Commentaires / Signaler un bug » dans le menu, ou par e-mail (ptcgtools@gmail.com).

## Licence

MIT License

---

<sub>PTCGL Tracker est un outil non officiel créé par des fans. Il n'est ni affilié, ni approuvé, ni sponsorisé par The Pokémon Company, Nintendo, Creatures Inc. ou GAME FREAK inc. Pokémon et les noms associés sont des marques de leurs propriétaires respectifs.</sub>
