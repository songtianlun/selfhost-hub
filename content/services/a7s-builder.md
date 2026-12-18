---
id: a7s-builder
name: a7S Builder
description: 基于 TanStack Start 与 React 的 MIT 开源 Agent 原生全栈项目脚手架，支持完全自主部署到开发者自己的 Cloudflare 账号。
tags:
  - MIT
  - TypeScript
  - React
  - Cloudflare
category: 开发工具
website: 'https://builder.a7s.ai'
repo: 'https://github.com/A7s-AI/a7s-builder'
updatedAt: '2026-12-16T00:00:00.000Z'
---

a7S Builder 是一个采用 MIT 协议、基于 TanStack Start 与 React 构建的 Agent 原生全栈脚手架，用于将完整 Web 与 AI 产品自主部署到开发者自己的 Cloudflare 账号。项目以 Cloudflare Workers（含静态资源）、D1、私有 R2 及可选 Cloudflare Containers 为核心底座，全程使用官方 `cf` CLI 与 `cloudflare.config.ts` 管理，不依赖 `wrangler`。

## 主要特性

- **100% Cloudflare 原生底座**：以 Cloudflare Workers + D1 + 私有 R2 为基础，内置 Cloudflare Email 事务邮件、可选 Turnstile 人机校验、Queues、Cron 与 Serverless Cloudflare Containers（覆盖 FFmpeg 媒体渲染容器池与可选隔离沙箱执行），全程零 `wrangler`。
- **两层按需模块架构**：第一层提供 10 个按需物理模块（覆盖发布助手、图像、视频、语音合成、对外 Agent API、媒体渲染、沙箱执行、营销站外壳、可选 A7s.ai 分析集成及商业化积分账务），支持通过 `--add` 增量追加并自动保留已定制的首页 `src/routes/index.tsx`；第二层在商业化模块内通过配置开关渐进启用免费登录、`/account`、Google OAuth、PBKDF2 邮箱密码、团队空间、Agent API 密钥与结账收款，无需修改 D1 迁移链。
- **三网关支付与严格账本隔离**：支持 Stripe、Dodo Payments 与 Waffo Pancake 三家支付网关，覆盖订阅、积分包与一次性买断三种计费模式，内置 D1 原子积分账本、个人与团队空间隔离、Webhook 验签幂等及 `/owner/directory` 后台管理。
- **多语言与 Agent 对外能力**：内置 8 种语言（英文、简体中文、日语、韩语、德语、法语、西班牙语、葡萄牙语）的界面、营销路由（`/landing`、`/pricing`、`/blog`、`/changelog`、`/waitlist`）、法务页与邮件模板；支持按需开放 `/api/v1/media/tasks` REST API、Streamable HTTP `/mcp` 与 `/agent.md`，并可按需接入 A7s Analytics 行为分析。

## 本地预览与部署

环境需要 Node.js 24 LTS+（`>=24.0.0`）与 `pnpm 10.34.5`。本地预览以 Demo Mode 运行，无需 Docker、API 密钥或商户账号；仅在本地首次构建或修改可选的 FFmpeg 容器镜像时才需要 Docker Buildx（`linux/amd64`）。

```sh
git clone --depth 1 --branch main https://github.com/A7s-AI/a7s-builder.git a7s-builder
cd a7s-builder
pnpm create:starter --target ../my-product --modules image,marketing,commerce --plan
pnpm create:starter --target ../my-product --modules image,marketing,commerce
cd ../my-product
pnpm install --frozen-lockfile
pnpm dev
```

本地验证通过后，可执行 `pnpm run deploy:check --profile default` 检查配置，并通过 `pnpm run deploy --profile default --url "$ORIGIN" --secrets-file "$SECRET_FILE" --create-missing --apply-migrations` 部署到自己的 Cloudflare 账号。

完整前置要求、增量 `--add` 用法与断点恢复说明请参见[中文安装与部署指南](https://github.com/A7s-AI/a7s-builder/blob/main/docs/INSTALLATION.zh-CN.md)。
