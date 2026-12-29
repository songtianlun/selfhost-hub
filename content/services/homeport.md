---
id: homeport
name: Homeport
description: 家庭服务器仪表盘，可在同一页面安装、更新、备份和迁移 Docker 容器。
tags:
  - AGPL-3.0
  - Docker
  - Nodejs
category: 信息聚合
website: 'https://protagonistlabs.app/homeport/?utm_source=selfhost-hub&utm_medium=listing&utm_campaign=growth-2026-12'
repo: 'https://github.com/limburatorul/homeport'
---

Homeport 为每台服务器上运行的每个应用显示一个磁贴，并在同一页面管理背后的 Docker 容器，无需编写 YAML。

更新前会先备份应用，因此可以连同当时的数据一起恢复旧版本。备份可每天定时或手动执行，也可以在另一台服务器上恢复。把应用拖到另一台服务器上，它会连同设置和文件一起迁移过去。每个应用都可以有自己的 HTTPS 名称，使用免费的 DuckDNS 名称或 Cloudflare 上的域名，路由器无需开放端口。商店提供来自四个 CasaOS 格式社区商店的 550 多个应用，也可以粘贴自己的 Compose 文件。

它以单个容器运行在装有 Docker 的 Linux 服务器上，支持 64 位 x86；也提供 ARM 镜像，但尚未实际测试。无需账号，没有遥测。它需要访问 Docker 套接字，这等同于拥有服务器的全部权限，因此请勿将其端口暴露到互联网；更改操作需要输入安装时设置的密码。[Docker 命令（英文）](https://github.com/limburatorul/homeport#install) · [演示](https://protagonistlabs.app/homeport/demo/)
