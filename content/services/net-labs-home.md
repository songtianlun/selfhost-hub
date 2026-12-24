---
id: net-labs-home
name: Net Labs Home
description: 面向整个家庭网络的 DNS 过滤器，可按设备设置屏蔽的服务、上网时段和安全搜索。
tags:
  - C#
  - Docker
  - GPL-3.0
category: 网络工具
website: 'https://protagonistlabs.app/netlabs-home/?utm_source=selfhost-hub&utm_medium=listing&utm_campaign=growth-2026-12'
repo: 'https://github.com/limburatorul/netlabs-home'
---

Net Labs Home 是一个家用的小型 DNS 服务器。把路由器的 DNS 指向它之后，广告、跟踪器以及你选择的服务在所有设备上都不会得到解析，设备上无需安装任何软件。

它支持 AdGuard 语法的过滤列表、hosts 文件和纯域名列表。67 个服务（YouTube、TikTok、Roblox 等）都可以单独关闭；配置文件可以为一组设备或单个设备设置各自的屏蔽服务、断网时段和安全搜索。仪表盘会显示哪台设备请求了什么。

可通过 Docker 部署，也可运行在 Linux（x86-64 或 64 位 ARM，树莓派 3 及更新型号）、Windows 10 及更高版本和 macOS 上。无需账号，没有遥测。启动后请立即设置密码：在此之前，网络中的任何人都可以设置。[Docker 命令（英文）](https://github.com/limburatorul/netlabs-home#readme)
