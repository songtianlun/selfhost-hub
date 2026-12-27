---
id: motsell-compose-check
name: MOTSELL Compose Check
description: 离线检查 Docker Compose 配置并对比源端与目标端标准化 JSON，在跨主机迁移前发现卷名和挂载漂移。
tags:
  - MIT
  - Node.js
  - Docker
  - 迁移检查
category: 实用工具
website: 'https://motsell.com/tools/motsell-compose-check-en.html'
repo: 'https://github.com/motsell/compose-check'
---

MOTSELL Compose Check 用于在把 Docker Compose 服务迁移到新服务器、重命名项目或拆分栈之前，离线核对 `docker compose config --format json` 快照。

当项目目录名发生变化时，即使 `compose.yml` 完全一致，Docker Compose 也会生成不同的物理卷名与网络名前缀。Compose Check 会对比源端和目标端配置，标出隐式卷/网络命名漂移、宿主机 bind mount 路径、构建上下文、重启策略和端口映射差异，整个检查在本地完成，不上传配置。

## 使用方式

- **CLI（`@motsell/compose-check` `v0.2.1`）：** 在 Node.js 22+ 下运行 `npx -y @motsell/compose-check --file ./source.json --compare ./destination.json --json`（单文件检查使用 `--file`，请先从快照中移除敏感凭据）。
- **浏览器工具与 GitHub Action：** 提供独立本地网页检查工具和 CI Action（`uses: motsell/compose-check@v0.2.1`）。
- **遥测：** 无遥测，仅读取本地授权文件。[使用说明（英文）](https://github.com/motsell/compose-check#readme)
