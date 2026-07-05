[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

一款自动保存宝可梦集换式卡牌游戏Live（PTCGL）对战后显示的战斗日志的工具，内置仪表盘，可追踪您的胜负统计和卡组。

## 3.0.0 新功能

- 🌍 **支持任意语言** — 以前仅支持英语，现在追踪器可在 PTCGL 支持的所有语言（English、Español、Français、Deutsch、Italiano、Português）下运行，PTCGL Replayer 现在也能分析任意语言的日志。您不再需要将游戏切换为英语。
- 📊 **全新仪表盘** — 一个专用窗口，可查看本地胜负统计、登录您的 PTCGTools 账号，并一键导出卡组。
- 🍎 **macOS 原生版本** — 为 Apple Silicon 和 Intel Mac 分别提供经过代码签名的独立版本。

## 下载

[下载最新版本](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest)

| 操作系统 | 文件 |
|---|---|
| Windows | `PTCGL Tracker.exe` |
| macOS (Apple Silicon) | `PTCGL.Tracker.app.zip` |
| macOS (Intel) | `PTCGL.Tracker.app.x86_64.zip` |

> 不确定您的 Mac 是哪一种？点击苹果菜单 → “关于本机”。“Apple M1/M2/M3…” 表示 Apple Silicon；“Intel” 表示 Intel。

## 安装方法

### Windows

1. 下载 `PTCGL Tracker.exe`
2. 放置到任意文件夹并运行
3. 系统托盘中出现图标即表示启动完成

### macOS

1. 下载与您的 Mac 匹配的 zip（Apple Silicon 或 Intel）
2. 解压后将 `PTCGL Tracker.app` 移至应用程序文件夹
3. 首次启动时请右键 → “打开” 来运行

## ⚠️ PTCGL 设置（重要）

为了让战斗日志捕获正常工作，请在 PTCGL 中进行以下设置。

![PTCGL 设置](ptcgl-settings.png)

### 1. 启用窗口模式
`VIDEO OPTIONS` → **勾选 “WINDOWED”**

追踪器访问日志文件所必需。

### 2. 显示卡牌 ID
`BATTLE LOG SETTINGS` → **取消勾选 “HIDE CARD IDS FROM EXPORT”**

没有卡牌 ID 时，日志中不会显示卡牌图片。

> 💡 **语言：** 从 3.0.0 起，您可以使用 PTCGL 支持的任意语言进行游戏——不再需要将其设置为英语。

## 使用方法

1. 启动 PTCGL Tracker（常驻系统托盘）
2. 在 PTCGL 中结束一场对战
3. 结果画面的 “BATTLE LOG” 按钮会被自动点击
4. 战斗日志会自动保存到 `~/PTCGLLogs/`

## 仪表盘

从托盘菜单打开仪表盘即可：

- 📊 追踪您的本地胜负统计
- 🔑 登录您的 PTCGTools 账号
- 📤 一键导出卡组

## 上传到云端
在 PTCGTools 创建账号并登录后，您可以在 [PTCGL Replayer 网站](https://replay.ptcgtools.com) 管理您的对战日志和卡组。

## 自动更新

发布新版本时，应用启动时会显示通知。
可以通过托盘菜单轻松更新。

## 支持的语言

🇯🇵 日本語 | 🇺🇸 English | 🇨🇳 简体中文 | 🇫🇷 Français | 🇩🇪 Deutsch | 🇮🇩 Bahasa Indonesia | 🇮🇹 Italiano | 🇰🇷 한국어 | 🇧🇷 Português | 🇪🇸 Español | 🇹🇭 ภาษาไทย

## 运行环境

- Windows 10/11
- macOS 12+

## 许可证

MIT License

## 问题报告

Bug 和需求请通过 [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues) 提交。
