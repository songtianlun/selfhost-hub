---
id: backupgrid
name: BackupGrid
description: 零外部依赖、单容器自托管多厂商备份审计看板（Node.js 24 + 原生 SQLite），内置 SMTP 邮件解析器，专抓退出码为 0 却体积骤降的静默坏备份。
tags:
  - Node.js
  - SQLite
  - Docker
  - MIT
category: 系统监控
website: 'https://maffiay.github.io/backupgrid/'
repo: 'https://github.com/Maffiay/backupgrid'
---

BackupGrid 是一款基于 Node.js 24 与原生 `node:sqlite` 的零外部依赖单容器自托管备份审计看板（支持 WAL 安全在线快照 `backupgrid snapshot`）。

内置轻量 SMTP 端口（`:2525`）与 HTTP Webhook 接口，统一解析 Veeam、Proxmox VE/PBS、群晖 Hyper Backup、TrueNAS、Duplicati、Restic、Borg、Kopia 与 `pg_dump` 备份完成邮件，自动捕获退出码为 0 但体积骤降至几 KB 的静默坏备份，并生成 30 天合规热力图。
