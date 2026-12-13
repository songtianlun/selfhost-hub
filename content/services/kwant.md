---
id: "kwant"
name: "kwant"
description: "开源的 AI 机器人团队，单个 Rust 二进制文件：机器人通过 @提及 交接工作，例行任务可按计划或 webhook 运行，有风险的步骤会等待你的批准。"
tags:
  - "AGPL-3.0"
  - "Docker"
  - "Rust"
category: "AI工具"
website: "https://kwant.si"
repo: "https://github.com/alexsergivan/kwant"
---

kwant 是一个自托管的 AI 机器人团队，可运行在你的笔记本或 VPS 上。单个 Rust 二进制文件同时提供网页应用，并把数据保存在 SQLite 中。它是 Grok Bot、Claude Duet 和 Dots 的开源自托管替代品。

## 主要功能

- **机器人团队**：机器人通过 @提及 互相交接工作，任务保存在卡片上。
- **例行任务**：按计划或通过 webhook 运行。
- **审批**：有风险的步骤会等待你的批准，也可以在手机上通过 Telegram 批准。
- **检查**：任务只有在检查命令以 0 退出后才会标记为 Verified。
- **使用你自己的账号**：支持 Claude、Codex 或 Grok 账号、API 密钥或本地模型。
- **空间**：工作和家庭的机器人、账号与规则彼此分开。

## 部署要求

- Docker 镜像：`ghcr.io/alexsergivan/kwnt`（amd64 和 arm64），端口 8799，持久化卷挂载到 `/data`
- 通过 `KWNT_API_TOKEN` 设置登录令牌（至少 16 个字符）；未设置时 kwant 会自动生成
- 文档：https://kwant.si/docs/install
