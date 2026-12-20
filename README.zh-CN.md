# 跨设备传图、剪贴板与文件传输工具实测对比指南（2026）

> 面向开发者与多设备办公人群的 **15 款跨系统传输工具硬核参数对比表** —— 覆盖 **iPhone / 安卓 / 华为鸿蒙 ↔ Mac / Windows / Linux / AI 编程终端**，实测「电脑挂 TUN 代理 / 企业 VPN、手机 5G 跨网、拍照直贴剪贴板耗时、隐私加密与 AI MCP 直读」。

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**打开在线交互选型器 →**](https://campaste.app/finder/)

---

## ⚡ 10 秒按场景选对工具（不花冤枉钱，不装多余软件）

| 你的真实设备与场景 | 首选推荐工具 | 推荐理由 |
| :--- | :--- | :--- |
| **家庭同 Wi-Fi 互传几个 G 的大视频 / 压缩包** | **[LocalSend](https://localsend.org/)**（免费开源 MIT） | 跑满局域网带宽、全平台支持，传大文件天花板，完全不需要买付费工具。 |
| **异地 / 跨网络传几个 G 的视频原片** | **[Blip](https://blip.net/)**（个人免费） | 支持跨网直传超大文件（需双端装 App 并注册登录账号）。 |
| **多设备文件夹 24 小时后台双向同步**（如 Obsidian 笔记） | **[Syncthing](https://syncthing.net/)**（免费开源） | 去中心化块级增量同步，稳如磐石。 |
| **安卓 ↔ Windows / Linux 局域网纯文本剪贴板与通知同步** | **[KDE Connect](https://kdeconnect.kde.org/)**（免费开源） | 局域网纯文字剪贴板、媒体控制与通知镜像首选。 |
| **Mac 挂了 Clash/Surge TUN 代理或公司 VPN 导致 AirDrop 失灵** | **[CamPaste](https://campaste.app/)**（秒贴图片）或 **Blip**（大文件） | 虚拟网卡会阻断苹果 `awdl0` 局域网多播；CamPaste 走标准 HTTPS 零知识密文，不受代理脑裂影响。 |
| **iPhone 拍照秒贴 Windows 10/11 剪贴板** | **[CamPaste](https://campaste.app/)** | 微软自带「连接至 Windows」在 iOS 上仅限蓝牙短信，无法同步 iPhone 照片到电脑剪贴板。 |
| **安卓 / 华为手机拍照秒贴 MacBook `Cmd+V` 剪贴板** | **[CamPaste](https://campaste.app/)**（免装 APK）或 **NearDrop**（传文件） | NearDrop 存进下载目录；CamPaste 手机免装 App，拍完 ~0.3 秒直贴当前输入框。 |
| **手机拍白板架构图 / 真机 UI 报错喂给 Claude Code、Codex、Cursor** | **[CamPaste](https://github.com/dll-create/campaste)**（MIT 开源 CLI/MCP） | 前端自动压至 2048px 黄金 OCR 清晰度，`AES-256-GCM` 端到端加密，支持 ~0.3s 自动粘贴 + 本地 MCP 一句话直读（绕过 Win/WSL 终端无法 `Ctrl+V` 贴图的 Bug）。 |
| **借用别人电脑、不能安装任何桌面软件** | **[PairDrop](https://pairdrop.net/)**（免费开源） | 纯浏览器 WebRTC 临时互传。 |

👉 **3 步点选匹配你的设备组合**：**[在线跨设备传图与剪贴板选型器](https://campaste.app/finder/)**

---

## 📊 15 款主流跨端传输工具技术参数全表

| 工具 | 支持系统组合 | 挂 VPN / 5G 跨网可用？ | 手机需装 App？ | 快门 → 电脑粘贴步数 | 隐私与加密架构 | AI 编程 MCP 直读 | 开源与价格 |
| :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| **[LocalSend](https://localsend.org/)** | iOS / 安卓 / Mac / Win / Linux | ❌ 需同网段且无 AP 隔离 | 需装 App | 4～5 步（落盘后再打开复制） | 局域网点对点 TLS | ❌ | MIT 免费开源 |
| **AirDrop / 通用剪贴板** | 仅限 iOS ↔ macOS | ⚠️ 挂 TUN 代理/企业 VPN 易断 | 系统内置 | 正常 2 步；抽风时卡「等待中」 | 苹果 AWDL 加密 | ❌ | 系统内置 |
| **[CamPaste](https://campaste.app/)**（[开源 CLI/MCP](https://github.com/dll-create/campaste)） | iOS / 安卓 → Mac / Win / CLI | ✅ Wi-Fi / 代理 / 5G 全通 | **免装 App**（扫码加桌面） | **1 步（~0.3s 自动粘贴）** | **零知识 `AES-256-GCM` 内存阅后即焚** | ✅ **内置本地 MCP + Skill** | CLI/MCP MIT 开源 · 免费 5 张/天 · ¥49 买断 |
| **[PairDrop](https://pairdrop.net/)** | 任意现代浏览器 | ⚠️ 企业防火墙禁 UDP 易失败 | 免装（电脑也需开网页） | 5 步（切网页点接收 → 复制） | WebRTC DTLS | ❌ | GPL-3.0 免费开源 |
| **[Blip](https://blip.net/)** | iOS / 安卓 / Mac / Win | ✅ 支持跨网 | 双端装 App + 登录 | 存为本地文件 | TLS 传输加密 | ❌ | 个人免费 |
| **[KDE Connect](https://kdeconnect.kde.org/)** | 安卓 / Linux / Win / Mac | ❌ 仅局域网（跨网需组网） | 双端装 App | 文字自动；照片存为文件 | 局域网 TLS | ❌ | GPL 免费开源 |
| **[Taildrop](https://tailscale.com/kb/1106/taildrop)** | Tailnet 组网内全平台 | ⚠️ 与企业专有 VPN 易冲突 | 双端常驻 Tailscale | 存到下载目录 | WireGuard E2EE | ❌ | 个人免费 |
| **[NearDrop](https://github.com/grishka/NearDrop)** | 安卓 → macOS | ❌ 仅局域网 + 蓝牙 | 免装（用系统快速分享） | 存到 `~/Downloads` | Quick Share TLS | ❌ | GPL-3.0 免费开源 |
| **微软连接至 Windows** | 安卓（完整）/ iOS（仅短信）↔ Win | ✅ 安卓 · ❌ iPhone 不支持传图 | 需装 App + 微软账号 | 仅部分三星支持剪贴板 | 微软云 / 蓝牙 | ❌ | Windows 内置 |
| **微信文件传输助手 / Slack** | 登录账号即可 | ✅ 支持跨网 | 需在办公机登私人号 | 5～6 步（**默认压缩糊掉小字**） | ❌ 第三方云端明文留存 | ❌ | 免费 |

---

## 🔍 深度场景排错与对比实测

- [Mac 挂代理 / VPN 导致 AirDrop 失灵的原因与 5 种实测替代方案](https://campaste.app/compare/airdrop-not-working-on-vpn/)
- [iPhone 拍照如何最快粘贴到 Windows 10/11 剪贴板？（5 种方案步数实测）](https://campaste.app/compare/iphone-photo-to-windows-clipboard/)
- [安卓 / 华为手机配 MacBook：免装 APK 拍照秒贴 Mac 剪贴板方案对比](https://campaste.app/compare/android-photo-to-mac-clipboard/)
- [把手机白板草图与真机报错喂给 Claude Code、Codex 和 Cursor 的 5 种方式耗时实测](https://campaste.app/compare/paste-phone-photo-into-claude-code/)
- [解决 Windows Terminal / WSL2 下 Claude Code 与 Codex 无法 Ctrl+V 粘贴图片](https://campaste.app/compare/paste-image-claude-code-windows-wsl/)
