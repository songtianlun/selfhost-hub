---
id: a7s-builder
name: a7S Builder
description: An MIT-licensed, agent-native full-stack product starter built on TanStack Start and React for self-hosted deployment on your own Cloudflare account.
tags:
  - MIT
  - TypeScript
  - React
  - Cloudflare
category: Software Development
website: 'https://builder.a7s.ai'
repo: 'https://github.com/A7s-AI/a7s-builder'
updatedAt: '2026-12-16T00:00:00.000Z'
---

a7S Builder is an MIT-licensed, agent-native full-stack starter built with TanStack Start and React, designed to deploy directly to your own Cloudflare account. It runs on Cloudflare Workers (with Static Assets), D1, private R2, and optional Cloudflare Containers, managed exclusively through the official Cloudflare `cf` CLI and `cloudflare.config.ts` with zero `wrangler` dependency.

## Key Features

- **Cloudflare-Native Architecture**: Standardized on Cloudflare Workers, D1, and private R2, with optional Cloudflare Email Service, Turnstile bot protection, Queues, Cron triggers, and serverless Cloudflare Containers (including an FFmpeg media rendering pool and isolated agent execution sandboxes).
- **Two-Layer On-Demand Modularity**: Start lean by selecting from 10 physical modules covering launch workflows, image, video, TTS, external agent APIs, media rendering, sandboxes, marketing pages, optional A7s.ai analytics integration, and commerce/credit packs, then add modules incrementally with `--add` while preserving your customized `src/routes/index.tsx`. Within the commerce layer, enable free sign-in, `/account`, Google OAuth, PBKDF2 password auth, teams, Agent API keys, Turnstile, and checkout progressively via configuration switches without altering the D1 migration chain.
- **Multi-Gateway Billing & Ledger Isolation**: Built-in support for Stripe, Dodo Payments, and Waffo Pancake across subscriptions, credit packs, and one-time feature unlocks, backed by an atomic D1 credit ledger, personal/team workspace isolation, webhook signature verification, and an `/owner/directory` admin view.
- **Agent-Ready & Multilingual**: Includes 8 built-in languages (English, Simplified Chinese, Japanese, Korean, German, French, Spanish, and Portuguese) across UI, marketing routes (`/landing`, `/pricing`, `/blog`, `/changelog`, `/waitlist`), legal pages, and transactional emails. Supports exposing external product surfaces via `/api/v1/media/tasks`, Streamable HTTP `/mcp`, and `/agent.md`, plus optional A7s Analytics integration.

## Deployment & Local Preview

Requires Node.js 24 LTS+ (`>=24.0.0`) and `pnpm 10.34.5`. Local preview runs in Demo Mode with no Docker, API keys, or merchant accounts required; local Docker Buildx (`linux/amd64`) is only needed when building or modifying the optional FFmpeg container image locally.

```sh
git clone --depth 1 --branch main https://github.com/A7s-AI/a7s-builder.git a7s-builder
cd a7s-builder
pnpm create:starter --target ../my-product --modules image,marketing,commerce --plan
pnpm create:starter --target ../my-product --modules image,marketing,commerce
cd ../my-product
pnpm install --frozen-lockfile
pnpm dev
```

After verifying the build locally, run `pnpm run deploy:check --profile default` and deploy to your Cloudflare account with `pnpm run deploy --profile default --url "$ORIGIN" --secrets-file "$SECRET_FILE" --create-missing --apply-migrations`.

For full prerequisites, incremental `--add` usage, and deployment recovery steps, see the [Installation & Deployment Guide](https://github.com/A7s-AI/a7s-builder/blob/main/docs/INSTALLATION.md).
