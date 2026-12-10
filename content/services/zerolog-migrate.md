---
id: zerolog-migrate
name: ZeroLog Migrate
description: 开源（MIT）的 VMware ESXi 到 Proxmox VE 迁移工具套件，结合可本地自托管的 WebAssembly 离线规划器与 Rust 执行器（含 Docker 构建），无需专有 VDDK 即可执行冷迁移与 CBT 增量热迁移。
tags:
  - MIT
  - Rust
  - WebAssembly
  - Docker
  - Proxmox
  - 虚拟化
category: 服务器管理
website: 'https://zerolog.ch/migrate/'
repo: 'https://github.com/ZerologCH/zerolog-migrate'
---

ZeroLog Migrate 可在自有基础设施上本地规划并执行从 VMware ESXi 到 Proxmox VE 的虚拟机迁移，不依赖云端服务、账号登录或专有 VMware VDDK 库。WebAssembly 静态规划器（`web/`）与本地 Rust 执行器（`docker/Dockerfile`）均可从源码本地构建并自托管（同时提供公开静态演示页 [zerolog.ch/migrate](https://zerolog.ch/migrate/)）。

## 主要功能

- **浏览器离线规划器（WebAssembly）**：在本地 Web Worker 中解析 RVTools XLSX/CSV 和 VMX 文件，完成目标映射、N+1 集群容灾放置与迁移波次规划
- **本地 Rust 执行器与 CLI**：基于 VMware SOAP/`HttpNfcLease` 与 `qemu-img` 执行冷迁移及基于 CBT 的增量热迁移，不捆绑专有 VDDK
- **崩溃安全与分阶段回滚**：采用 SQLite WAL 日志、SHA-256 VMDK 备份校验、崩溃状态恢复与分阶段回滚机制
- **透明兼容性矩阵**：在 [SUPPORT-MATRIX.md](https://github.com/ZerologCH/zerolog-migrate/blob/main/docs/compatibility/SUPPORT-MATRIX.md) 中明确区分已验证组合（ESXi 6.7 U3 / 7.0 U3 / 8.0 U3 到 Proxmox VE 7.4 / 8.4 / 9.3.1，支持 NFS/ZFS/Ceph RBD）与未实测组合（如真实 vCenter 与 PVE 6.x）

## 部署要求

- Linux 主机或由源码 `docker/Dockerfile` 本地构建的非特权多阶段 Docker 容器（非 root UID 10001；目前未发布预构建公共镜像）
- 可选本地构建 WebAssembly 静态规划器（`wasm-pack` + `web/` 下的 `npm run build:offline` / `npm run build:runner`）
- 执行器需具备到源 ESXi 主机与目标 Proxmox VE 节点的网络连通性
- 文档：https://github.com/ZerologCH/zerolog-migrate#readme
