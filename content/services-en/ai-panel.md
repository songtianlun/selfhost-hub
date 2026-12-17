---
id: ai-panel
name: AI Panel
description: Self-hosted AI API gateway with OpenAI- and Anthropic-compatible endpoints, upstream key pooling with failover, and per-customer keys, balances and rate limits.
tags:
  - Go
  - React
  - Docker
  - MIT
category: Generative Artificial Intelligence (GenAI)
website: 'https://ai.dtok.io'
repo: 'https://github.com/ai-dashboad/ai-panel'
---

AI Panel puts one base URL in front of the upstream providers you already use. Apps, IDEs and SDKs call `/v1/chat/completions`, `/v1/messages` or `/v1/responses`, and the gateway forwards to OpenAI, Anthropic, Google, DeepSeek, OpenRouter or any OpenAI-compatible provider. It keeps a key pool with cooldown and circuit breaking, and fails over before the first byte.

Each customer gets their own key with a prepaid balance and RPM, TPM and concurrency limits. The React console covers providers, users and quotas, API keys, orders and usage analytics. Upstream keys are encrypted at rest.

Deploy with the one-command Linux installer (automatic HTTPS through Caddy), plain Docker, or Coolify. SQLite is the default and PostgreSQL is supported. [Documentation](https://docs.ai.dtok.io)
