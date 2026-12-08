[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

记录、回放并分析你的 Pokémon TCG Live（PTCGL）对战。无需多余操作：安装 Tracker 并登录后，每局对战的日志都会自动保存并上传，可以在 PTCGL Replayer 上逐回合回顾。支持 Windows 和 macOS，免费。

## 下载

| 系统 | 下载 |
|---|---|
| Windows | **[Microsoft Store（推荐）](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [直接下载 .exe](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple 芯片（M1 及以后）](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Intel Mac](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store（推荐）**: 带有 Microsoft 签名，杀毒软件很少报警。更新会自动送达。
>
> 不确定是哪种 Mac？打开苹果菜单 →“关于本机”。显示“Apple M1/M2/M3…”为 Apple 芯片，显示“Intel”为 Intel。

旧版本和更新记录请见 [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases)。

## ⚠️ 必须修改的 PTCGL 设置（只有这一项）

为了正确解析回放，请在 PTCGL 中将以下设置设为 **OFF**。只要关闭它，Tracker 和 Replayer 就能读取你的对战日志。

1. 打开 PTCGL 的设置画面（SETTINGS）。
2. 找到“BATTLE LOG SETTINGS”一栏。
3. **取消勾选“HIDE CARD IDS FROM EXPORT”**（OFF）。

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

日志中没有卡牌编号时，回放无法显示卡牌图片，上传也会失败。

> 如果日志没有保存，请在 `VIDEO OPTIONS` 中开启 **WINDOWED**。PTCGL 可以使用任何支持的语言游玩。

## 安装

### Windows

1. **Microsoft Store**：在[商店页面](https://apps.microsoft.com/detail/9NJ267DKPGZ0)点击“获取”。
2. **.exe**：下载 `PTCGL Tracker.exe`，放到任意文件夹并运行。无需安装。
3. 系统托盘出现图标即表示已启动。

> .exe 版和商店版不能同时运行。改用商店版时，请先退出 .exe 版，并在其托盘菜单中关闭“开机时自动启动”。设置、登录状态和已保存的日志会保留。

### macOS

1. 下载适合你的 Mac 的 zip（Apple 芯片或 Intel）。
2. 解压后将 `PTCGL Tracker.app` 移到“应用程序”文件夹。
3. 首次启动时，右键点击应用并选择“打开”。
4. 在“系统设置 → 隐私与安全性”的 **屏幕录制** 和 **辅助功能** 中允许 PTCGL Tracker，然后退出并重新启动 Tracker。

## 使用方法

1. 启动 PTCGL Tracker（常驻系统托盘 / 菜单栏）。
2. 在 PTCGL 中进行对战。
3. 在结算画面，Tracker 会自动点击“BATTLE LOG”。
4. 对战日志会自动保存到 `~/PTCGLLogs/`。

## 功能

- **回放与胜负记录** — 使用 PTCG Tools 账号登录后，日志会自动上传到 [PTCGL Replayer](https://replay.ptcgtools.com)，可以逐回合回顾对战。按卡组和赛季的胜负也会自动统计。
- **仪表板** — 从托盘菜单打开，可以查看最近的对战、胜负统计、分数曲线、Tracker 用户之间的分数排行榜以及比赛。
- **卡组 HUD** — 一键将 PTCGL 的卡组导出到 Tracker，并在游戏旁的小窗口中显示卡牌列表。
- **参加比赛** — 查找并报名 [PTCGL Tournament](https://tournament.ptcgtools.com) 的比赛。比赛当天会通知桌次分配和截止时间，桌次的对战日志也会自动发送。
- **在直播中展示卡组** — 使用 Twitch 扩展“PTCGL Deck Viewer”，观众可以查看你正在使用的卡组。

## 更新

- **Microsoft Store 版**：更新通过商店送达。Tracker 运行期间有新版本时，托盘菜单和仪表板会显示“更新”。
- **.exe 版 / macOS 版**：发布新版本时会显示通知，可从托盘菜单更新。
- 发布必需更新时，在更新之前只会暂停上传。对战日志会继续保存，并在更新后统一上传。参加比赛的当天不会暂停。

## 使用指南、服务条款和隐私政策

- [使用指南](https://tracker.ptcgtools.com/guide)
- [服务条款](https://tracker.ptcgtools.com/terms)
- [隐私政策](https://tracker.ptcgtools.com/privacy)

## 系统要求

- Windows 10 / 11
- macOS 12 及以上

## 支持的语言

- 应用：🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- 对战日志：PTCGL 支持的所有语言（English / Español / Français / Deutsch / Italiano / Português）

## 姊妹应用

- [PTCGL Replayer](https://replay.ptcgtools.com) — 逐回合回顾对战并查看胜率。
- [PTCGL Tournament](https://tournament.ptcgtools.com) — 查找并参加 PTCGL 线上比赛。
- [PokeVPN](https://pokevpn.com) — 为 Pokémon TCG Live 打造的 VPN。

## 反馈

如有问题或建议，请通过 [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues)、托盘菜单中的“反馈 / 报告问题”或邮件（ptcgtools@gmail.com）联系我们。

## 许可证

MIT License

---

<sub>PTCGL Tracker 是非官方的粉丝自制工具，与 The Pokémon Company、Nintendo、Creatures Inc.、GAME FREAK inc. 及其关联公司无任何关系。Pokémon 及相关名称是其各自所有者的商标。</sub>
