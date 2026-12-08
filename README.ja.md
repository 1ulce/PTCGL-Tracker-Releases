[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

PTCGL（ポケモンカードゲームライブ）の対戦を記録・再生・分析。余計な操作は要りません。Tracker を入れてログインすれば、対戦が終わるたびにバトルログを自動で保存・アップロードし、PTCGL Replayer でターンごとに振り返れます。Windows / macOS 対応、無料です。

## ダウンロード

| OS | ダウンロード |
|---|---|
| Windows | **[Microsoft Store（おすすめ）](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [exe を直接ダウンロード](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple シリコン（M1 以降）](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Intel Mac](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store（おすすめ）**: Microsoft の署名付きなので、ウイルス対策ソフトに警告されにくくなります。更新も自動で届きます。
>
> どちらの Mac か分からない場合は、アップルメニュー →「この Mac について」を確認してください。「Apple M1/M2/M3…」なら Apple シリコン、「Intel」なら Intel です。

過去のバージョンと更新履歴は [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases) にあります。

## ⚠️ PTCGL のバトルログ設定（これだけは必ず）

リプレイを正しく解析するために、PTCGL で次の設定を **OFF** にしてください。これさえ OFF になっていれば、Tracker と Replayer がバトルログを読み取れます。

1. PTCGL の設定画面（SETTINGS）を開く
2. 「BATTLE LOG SETTINGS」の欄を探す
3. **「HIDE CARD IDS FROM EXPORT」のチェックを外す**（OFF）

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

カード番号がログに含まれないと、リプレイでカード画像を表示できず、アップロードも失敗します。

> ログが保存されないときは、`VIDEO OPTIONS` の **WINDOWED** をオンにしてください。PTCGL はどの言語でプレイしてもかまいません。

## インストール方法

### Windows

1. **Microsoft Store**: [ストアのページ](https://apps.microsoft.com/detail/9NJ267DKPGZ0)で「入手」を押します。
2. **exe**: `PTCGL Tracker.exe` をダウンロードし、好きなフォルダに置いて実行します。インストール作業はありません。
3. システムトレイにアイコンが表示されれば起動完了です。

> exe 版とストア版は同時に起動できません。ストア版に乗り換えるときは、exe 版を終了し、トレイメニューの「起動時に自動起動」をオフにしてから入れてください。設定・ログイン・保存したログはそのまま引き継がれます。

### macOS

1. お使いの Mac に合った zip（Apple シリコン用 / Intel 用）をダウンロードします。
2. 展開して `PTCGL Tracker.app` をアプリケーションフォルダに移動します。
3. 初回は右クリック →「開く」で起動します。
4. 「システム設定 → プライバシーとセキュリティ」の **画面収録** と **アクセシビリティ** で PTCGL Tracker を許可し、Tracker を一度終了して起動し直します。

## 使い方

1. PTCGL Tracker を起動します（システムトレイ / メニューバーに常駐します）。
2. PTCGL で対戦します。
3. リザルト画面の「BATTLE LOG」ボタンが自動でクリックされます。
4. バトルログが `~/PTCGLLogs/` に自動で保存されます。

## できること

- **リプレイと勝敗の記録** — PTCG Tools アカウントでログインすると、ログが [PTCGL Replayer](https://replay.ptcgtools.com) に自動でアップロードされ、対戦をターンごとに振り返れます。デッキ別・シーズン別の勝敗も自動で集計されます。
- **ダッシュボード** — トレイメニューから開くと、最近の対戦・勝敗の集計・レートのグラフ・Tracker 利用者のレートランキング・大会をまとめて見られます。
- **デッキの HUD** — PTCGL のデッキをワンクリックで Tracker にエクスポートし、そのカード一覧をゲームの横の小さなウィンドウで表示できます。
- **大会への参加** — [PTCGL Tournament](https://tournament.ptcgtools.com) の大会を探して申し込めます。当日は卓の割り当てや締切を通知し、卓の対戦ログも自動で送ります。
- **配信にデッキを表示** — Twitch 拡張「PTCGL Deck Viewer」と連携すると、配信画面から視聴者が今のデッキを見られます。

## アップデート

- **Microsoft Store 版**: 更新はストアから届きます。Tracker の起動中に新しいバージョンが出たときは、トレイメニューとダッシュボードに「アップデート」が表示されます。
- **exe 版 / macOS 版**: 新しいバージョンが出ると通知が表示されます。トレイメニューから更新できます。
- 必須のアップデートが出たときは、更新するまでアップロードだけを止めます。バトルログの保存は続き、更新したあとにまとめて送ります。参加中の大会の当日は止めません。

## 使い方・利用規約・プライバシーポリシー

- [使い方](https://tracker.ptcgtools.com/ja/guide)
- [利用規約](https://tracker.ptcgtools.com/ja/terms)
- [プライバシーポリシー](https://tracker.ptcgtools.com/ja/privacy)

## 動作環境

- Windows 10 / 11
- macOS 12 以降

## 対応言語

- アプリ: 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- バトルログ: PTCGL が対応するすべての言語（English / Español / Français / Deutsch / Italiano / Português）

## 姉妹アプリ

- [PTCGL Replayer](https://replay.ptcgtools.com) — 対戦をターンごとに振り返り、勝率を確認できます。
- [PTCGL Tournament](https://tournament.ptcgtools.com) — PTCGL のオンライン大会を見つけて参加できます。
- [PokeVPN](https://pokevpn.com) — ポケモンカードゲームライブのための VPN です。

## 問題報告・要望

バグや要望は [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues)、トレイメニューの「改善・不具合・報告」、またはメール（ptcgtools@gmail.com）でお知らせください。

## ライセンス

MIT License

---

<sub>PTCGL Tracker は非公式のファンメイドツールであり、株式会社ポケモン、Nintendo、Creatures Inc.、GAME FREAK inc. およびその関連会社とは一切関係ありません。Pokémon および関連する名称は各権利者の商標です。</sub>
