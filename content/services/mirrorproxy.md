---
id: mirrorproxy
name: MirrorProxy
description: 在自己的域名下按需代理和缓存软件包、容器镜像与 GitHub 发布文件，供开发机和 CI 使用。
tags:
  - Rust
  - Docker
  - MIT
category: 开发工具
website: 'https://sina.dev'
repo: 'https://github.com/inbjo/MirrorProxy'
updatedAt: '2026-12-14T00:00:00.000Z'
---

MirrorProxy 让开发机和 CI 通过同一域名拉取 Docker Hub 镜像、npm 和 PyPI 软件包、Cargo 依赖及 GitHub 发布文件。服务端按请求从上游读取内容，可设置磁盘缓存容量，无需提前同步完整仓库。

管理员可以在 Web 控制台查看上游健康状态和流量，配置故障转移，并按用户或团队分配访问权限和流量配额。Windows、macOS 和 Linux 用户可通过命令行客户端预览改源操作、备份配置并回滚。

支持 Docker Compose 或 Linux 二进制部署，使用 SQLite 保存服务配置等数据。[中文部署指南](https://github.com/inbjo/MirrorProxy/wiki/Deployment-zh-CN)
