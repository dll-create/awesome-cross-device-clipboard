# Awesome Cross-Device Clipboard & Photo Transfer [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A practical, benchmarked engineering comparison of **15 tools** for moving photos, screenshots, clipboard items, and files between **iPhone / Android** and **macOS / Windows / Linux / Terminal AI Agents** — tested across corporate TUN VPNs, cellular 5G, and AP-isolated office Wi-Fi.

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**Interactive Web Picker →**](https://campaste.app/en/finder/)

![2026 Cross-Device Photo & Clipboard Benchmark](./assets/benchmark-matrix-2026.png)

---

## ⚡ 10-Second Decision Matrix ("Which tool should I actually install?")

Do not install a paid tool when a free open-source one fits your job, and do not fight LAN discovery protocols when your work laptop runs a full-tunnel VPN.

| Your Exact Scenario | Best Tool | Why |
| :--- | :--- | :--- |
| **Multi-GB videos / ZIPs on home Wi-Fi** (any OS) | **[LocalSend](https://localsend.org/)** (Free, MIT) | Full LAN Wi-Fi speed, zero cloud size caps, works across iOS, Android, Mac, Windows & Linux. |
| **Multi-GB raw files across different networks / 5G** | **[Blip](https://blip.net/)** (Free personal) | Handles huge cross-network transfers reliably (requires app + account login on both devices). |
| **Continuous 24/7 folder mirroring** (Obsidian, photo backup) | **[Syncthing](https://syncthing.net/)** (Free, MPL-2.0) | Battle-tested decentralized block-level folder sync. |
| **Plain-text clipboard & notification sync** (Android ↔ Linux/Win) | **[KDE Connect](https://kdeconnect.kde.org/)** (Free, GPL) | Native LAN clipboard, media control, and notification bridge. |
| **iPhone + Mac on home Wi-Fi (no VPN)** | **AirDrop / Universal Clipboard** | Zero setup when both devices share one Apple ID and `awdl0` is unobstructed. |
| **Mac on Corporate VPN / TUN Proxy** (AirDrop stuck on *"Waiting..."*) | **[CamPaste](https://campaste.app/en/)** (photos/clipboard) or **[Blip](https://blip.net/)** (large files) | Corporate VPNs block local `awdl0`/mDNS multicast; outbound HTTPS ciphertext passes cleanly. |
| **iPhone photo → Windows 10/11 `Ctrl+V` clipboard** | **[CamPaste](https://campaste.app/en/)** | Windows Phone Link on iOS is Bluetooth-only and cannot sync iPhone photos to the Windows clipboard. |
| **Android photo → Mac `Cmd+V` clipboard** (zero Android APK) | **[CamPaste](https://campaste.app/en/)** or **[NearDrop](https://github.com/grishka/NearDrop)** (files) | NearDrop receives Quick Share files into `~/Downloads`; CamPaste auto-pastes straight into the active window in ~0.3s. |
| **Snap whiteboard / mobile UI bug → Claude Code, Codex, Cursor, or WSL** | **[CamPaste](https://github.com/dll-create/campaste)** (MIT CLI/MCP, Free 5/day) | Resizes to 2048px sharp OCR on-device, encrypts with `AES-256-GCM`, auto-pastes in ~0.3s, and exposes a local stdio MCP server (`get_latest_phone_photo`) bypassing Windows Terminal / WSL `Ctrl+V` bugs. |
| **Borrowed computer where you cannot install anything** | **[PairDrop](https://pairdrop.net/)** (Free, GPL) | Pure WebRTC browser-to-browser transfer. |

👉 **Try the interactive 3-click filter version:** **[Cross-Device Tool Finder](https://campaste.app/en/finder/)**

---

## 📊 Full 15-Tool Technical Benchmark

Tested on Apple Silicon macOS, Windows 11 24H2, Ubuntu/WSL2, iOS 26 Safari, and Android 15 Chrome.

| Tool | Supported OS Pairs | Works on Corporate VPN / 5G? | Mobile App Install? | Shutter → Desktop Paste Steps | Encryption / Privacy | AI Agent MCP / CLI | License / Price |
| :--- | :--- | :---: | :---: | :--- | :--- | :---: | :--- |
| **[LocalSend](https://localsend.org/)** | iOS, Android, Mac, Win, Linux | ❌ Same LAN subnet only | Yes | 4–5 steps (save file → copy) | LAN point-to-point TLS | ❌ | MIT (Free) |
| **[AirDrop / Handoff](https://support.apple.com/en-us/102420)** | iOS ↔ macOS only | ⚠️ Fails on TUN/MDM VPNs | Built-in | 2 steps (when Handoff works) | Apple AWDL / TLS | ❌ | Built-in |
| **[CamPaste](https://campaste.app/en/)** ([CLI/MCP repo](https://github.com/dll-create/campaste)) | iOS, Android → Mac, Win, CLI | ✅ Wi-Fi, VPN & 5G | **No** (Browser QR / WebApp) | **1 tap (~0.3s auto-paste)** | **Zero-knowledge `AES-256-GCM` + RAM wipe** | ✅ **Stdio MCP + Skill** | MIT CLI/MCP · Free 5/day · $19 once |
| **[PairDrop](https://pairdrop.net/)** | Any modern browser | ⚠️ WebRTC UDP often blocked | **No** (PC tab must stay open) | 5 steps (accept download → copy) | WebRTC DTLS | ❌ | GPL-3.0 (Free) |
| **[Blip](https://blip.net/)** | iOS, Android, Mac, Win | ✅ Cross-network | Yes + Account login | Saves file to disk | TLS in transit | ❌ | Free personal |
| **[KDE Connect](https://kdeconnect.kde.org/)** | Android, iOS, Linux, Win, Mac | ❌ LAN UDP (unless on Tailscale) | Yes | Auto for text; manual for photos | LAN TLS | ❌ | GPL-2.0+ (Free) |
| **[Taildrop (Tailscale)](https://tailscale.com/kb/1106/taildrop)** | iOS, Android, Mac, Win, Linux | ⚠️ Conflicts with corporate VPNs | Yes (Tailscale VPN) | Saves to Taildrop folder | WireGuard E2EE | ❌ | Free personal tier |
| **[NearDrop](https://github.com/grishka/NearDrop)** | Android → macOS | ❌ LAN + BLE only | Built-in Quick Share | Saves to `~/Downloads` | Quick Share TLS | ❌ | GPL-3.0 (Free) |
| **[Microsoft Phone Link](https://www.microsoft.com/en-us/windows/sync-across-your-devices)** | Android (full) / iOS (SMS) ↔ Win | ✅ Android · ❌ iOS photos | Link to Windows + MS Account | Samsung only; **no iPhone photo clipboard** | MS Cloud / Bluetooth | ❌ | Built-in |
| **[Syncthing](https://syncthing.net/)** | Android, Mac, Win, Linux (` Möbius` on iOS) | ✅ Relay fallback | Yes | Background folder sync (10–60s) | TLS + Device IDs | ❌ | MPL-2.0 (Free) |
| **[OpenMTP](https://openmtp.ganeshrvel.com/)** | Android ↔ macOS (USB-C) | ✅ Wired USB cable | No | Plug cable → drag file | Physical USB | ❌ | MIT (Free) |
| **[Termius SFTP](https://termius.com/)** | iOS, Android → SSH Linux/Mac | ✅ SSH reachable hosts | Yes + Account | Manual SFTP upload + copy path | SSHv2 | ❌ | Freemium |
| **[Pushbullet](https://www.pushbullet.com/)** | Android ↔ Win / Browser | ✅ Cloud | Yes + Account | 3–4 steps | Cloud-stored | ❌ | Freemium (Android-focused) |
| **iCloud Photos for Windows** | iPhone → Windows | ✅ Cloud | Built-in | 30–90s cloud sync delay + copy | Apple Cloud | ❌ | Freemium |
| **Slack / Telegram / WeChat Self-DM** | Any logged-in client | ✅ Cloud | Heavy app + personal login | 5–6 steps (**compresses small OCR text**) | ❌ Plaintext on chat servers | ❌ | Free |

---

## 🔍 Deep-Dive Troubleshooting & Workflow Guides

1. **[Why Corporate VPNs Break AirDrop on macOS (`awdl0` vs `utun`) & 5 Fixes](https://campaste.app/en/compare/airdrop-not-working-on-vpn/)**
2. **[Fastest Way to Paste an iPhone Photo onto the Windows 10/11 Clipboard](https://campaste.app/en/compare/iphone-photo-to-windows-clipboard/)**
3. **[Android / Pixel / Galaxy Photo to Mac Clipboard Without Sideloading APKs](https://campaste.app/en/compare/android-photo-to-mac-clipboard/)**
4. **[Benchmarking 5 Ways to Feed Whiteboard Sketches & Mobile Bugs into Claude Code, Codex & Cursor](https://campaste.app/en/compare/paste-phone-photo-into-claude-code/)**
5. **[Fixing `Ctrl+V` Image Paste Not Working in Claude Code & Codex on Windows Terminal / WSL2](https://campaste.app/en/compare/paste-image-claude-code-windows-wsl/)**

---

## 🤝 Contributing

Found a new open-source clipboard bridge, protocol change (e.g. iOS 26 WebClip behavior or Google Quick Share macOS support), or benchmark correction? Pull requests with reproducible latency/step measurements are welcome!

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
