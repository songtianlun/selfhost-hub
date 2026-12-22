---
id: proxy-workbench
name: Proxy Workbench
description: 收集公开的 HTTP 和 SOCKS 代理，用你指定的网站逐个检测，并通过一个端口轮换提供可用代理。
tags:
  - Python
  - Docker
  - MIT
category: 网络工具
website: 'https://davidvoitenko.github.io/proxy-workbench/'
repo: 'https://github.com/DavidVoitenko/proxy-workbench'
---

Proxy Workbench 从 100 多个公开列表或你自己的文件收集 HTTP、HTTPS 和 SOCKS 代理，通过每个代理向你指定的网站发送真实请求，只保留返回预期状态码、文字或 JSON 字段的代理。未通过的代理会标明原因，例如 TLS 错误、403、429 或验证码页面。

Compose 文件启动三个服务：定时重复检测的检测器、本地 HTTP API，以及在同一端口提供 HTTP 和 SOCKS5、并为每个连接选择可用代理的网关。两个端口在宿主机上只绑定回环地址，并需要令牌。网关提供 Prometheus 指标。

容器内没有网页界面。需要图形界面时，可使用 Windows 或 macOS 应用，或在 Linux 上安装 Python 包。[Docker 部署指南（英文）](https://github.com/DavidVoitenko/proxy-workbench/blob/main/docs/docker.md)
