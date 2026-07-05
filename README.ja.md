[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

ポケモンカードゲームライブ（PTCGL）の対戦後に表示されるバトルログを自動で保存するツールです。勝敗成績やデッキを管理できるダッシュボードを搭載しています。

## 3.0.0 の新機能

- 🌍 **すべての言語に対応** — これまでは英語のみでしたが、PTCGL が対応するすべての言語（English / Español / Français / Deutsch / Italiano / Português）で動作するようになりました。PTCGL Replayer 側もすべての言語のログを分析できるようになったため、ゲームを英語に切り替える必要はもうありません。
- 📊 **ダッシュボードを新搭載** — ローカルの勝敗成績の確認、PTCGTools アカウントへのログイン、ワンクリックでのデッキのエクスポートができる専用ウィンドウです。
- 🍎 **macOS ネイティブ対応** — Apple Silicon 用と Intel 用、それぞれ署名済みのビルドを用意しました。

## ダウンロード

[最新版をダウンロード](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest)

| OS | ファイル |
|---|---|
| Windows | `PTCGL Tracker.exe` |
| macOS (Apple Silicon) | `PTCGL.Tracker.app.zip` |
| macOS (Intel) | `PTCGL.Tracker.app.x86_64.zip` |

> どちらの Mac か分からない場合は、アップルメニュー → 「この Mac について」を確認してください。「Apple M1/M2/M3…」なら Apple Silicon、「Intel」なら Intel です。

## インストール方法

### Windows

1. `PTCGL Tracker.exe` をダウンロード
2. 任意のフォルダに配置して実行
3. システムトレイにアイコンが表示されれば起動完了

### macOS

1. お使いの Mac に合った zip（Apple Silicon 用 / Intel 用）をダウンロード
2. 展開して `PTCGL Tracker.app` をアプリケーションフォルダに移動
3. 初回起動時は右クリック → 「開く」で実行

## ⚠️ PTCGLの設定（重要）

バトルログの取得を正しく機能させるために、PTCGL側で以下の設定を行ってください。

![PTCGLの設定](ptcgl-settings.png)

### 1. ウィンドウモードを有効化
`VIDEO OPTIONS` → **「WINDOWED」にチェック**

トラッカーがログファイルにアクセスするために必須です。

### 2. カードIDを表示する
`BATTLE LOG SETTINGS` → **「HIDE CARD IDS FROM EXPORT」のチェックを外す**

カードIDがないとログにカード画像が表示されません。

> 💡 **言語について:** 3.0.0 からは PTCGL が対応するどの言語でもプレイできます。英語に設定する必要はもうありません。

## 使い方

1. PTCGL Tracker を起動（システムトレイに常駐）
2. PTCGL でバトルを終了
3. リザルト画面の「BATTLE LOG」ボタンが自動でクリックされる
4. バトルログが `~/PTCGLLogs/` に自動保存される

## ダッシュボード

トレイメニューからダッシュボードを開くと、次のことができます。

- 📊 ローカルの勝敗成績を確認
- 🔑 PTCGTools アカウントにログイン
- 📤 ワンクリックでデッキをエクスポート

## クラウドにアップロード
PTCGToolsにアカウントを作成し、ログインをすると、[PTCGL Replayerのwebサイト](https://replay.ptcgtools.com)であなたの対戦ログやデッキが管理できます。

## 自動アップデート

新しいバージョンがリリースされると、アプリ起動時に通知が表示されます。
トレイメニューから簡単にアップデートできます。

## 対応言語

🇯🇵 日本語 | 🇺🇸 English | 🇨🇳 简体中文 | 🇫🇷 Français | 🇩🇪 Deutsch | 🇮🇩 Bahasa Indonesia | 🇮🇹 Italiano | 🇰🇷 한국어 | 🇧🇷 Português | 🇪🇸 Español | 🇹🇭 ภาษาไทย

## 動作環境

- Windows 10/11
- macOS 12+

## ライセンス

MIT License

## 問題報告

バグや要望は [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues) からお願いします。
