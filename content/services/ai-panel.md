---
id: ai-panel
name: AI Panel
description: 自托管 AI API 网关，提供兼容 OpenAI 和 Anthropic 的接口，支持上游密钥池与故障转移，并可为每位客户分配独立密钥、余额和限流。
tags:
  - Go
  - React
  - Docker
  - MIT
category: AI工具
website: 'https://ai.dtok.io'
repo: 'https://github.com/ai-dashboad/ai-panel'
---

AI Panel 在你已有的上游模型服务前提供统一的接入地址。应用、IDE 和 SDK 调用 `/v1/chat/completions`、`/v1/messages` 或 `/v1/responses`，网关再转发到 OpenAI、Anthropic、Google、DeepSeek、OpenRouter 或任何兼容 OpenAI 的服务。它维护带冷却和熔断的密钥池，并在返回首字节之前完成故障转移。

每位客户拥有独立密钥、预付余额以及 RPM、TPM 和并发限制。React 控制台涵盖上游服务、用户与额度、API 密钥、订单和用量统计。上游密钥加密存储。

支持一条命令的 Linux 安装脚本（通过 Caddy 自动配置 HTTPS）、Docker 和 Coolify 部署。默认使用 SQLite，也支持 PostgreSQL。[文档](https://docs.ai.dtok.io)
