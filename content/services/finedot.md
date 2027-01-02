---
id: finedot
name: FineDot
description: 专为 Apple Silicon 双 Mac 打造的原生远程桌面，支持局域网/Tailscale 端到端直连（无云中继/免账号）、4:2:2 10-bit 清晰文字与最高 120 Hz 顺滑滚屏
tags:
  - "⊘ Proprietary"
  - macOS
  - 网络
  - 远程桌面
category: 网络工具
website: 'https://finedot.app/zh/'
---

FineDot 是一款基于原生 Swift/AppKit 打造的 Apple Silicon 双 Mac 远程桌面工具（双端需 macOS 15 Sequoia 或更高版本，提供苹果公证直装 DMG），面向在局域网或 Tailscale 私网中用 MacBook 远程主力 Mac mini / Mac Studio 的开发者与多机用户。

## 主要功能

- **端到端直连免中继**：基于局域网或 Tailscale 直接连接并加密传输，无需注册 FineDot 账号，也不经过任何第三方云端中继服务器。
- **4:2:2 10-bit 清晰文字**：针对代码编辑器、终端与中文字体优化色度采样，告别传统 VNC / 屏幕共享 4:2:0 带来的小字发虚问题。
- **最高 120 Hz 顺滑滚屏**：适配 ProMotion 等高刷屏（实际帧率视显示器硬件、设置、负载与网络条件而定）。
- **原生输入法与双向剪贴板**：支持本地/远端 macOS 原生输入法切换，支持双向文字与截图剪贴板同步，并支持远端重启或 VPN/IP 变化后自动重连。
- **授权模式**：被控端无限免费；控制端提供 30 天内 14 个活跃日免费试用（免绑卡）及一次买断制，无月费订阅。
