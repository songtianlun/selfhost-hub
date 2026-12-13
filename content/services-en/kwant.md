---
id: "kwant"
name: "kwant"
description: "Open-source team of AI bots in one Rust binary: bots hand work over with @mentions, routines run on a schedule or a webhook, and risky steps wait for your approval."
tags:
  - "AGPL-3.0"
  - "Docker"
  - "Rust"
category: "Generative Artificial Intelligence (GenAI)"
website: "https://kwant.si"
repo: "https://github.com/alexsergivan/kwant"
---

kwant is a self-hosted team of AI bots that runs on your laptop or a VPS. One Rust binary serves the web app and keeps everything in SQLite. It is an open-source, self-hosted alternative to Grok Bot, Claude Duet and Dots.

## Key Features

- **Bot teams**: Bots hand work to each other with @mentions and keep it on cards.
- **Routines**: Run on a schedule or from a webhook.
- **Approvals**: Risky steps wait for your approval, including from Telegram on your phone.
- **Checks**: A task is only marked Verified once its check command exits 0.
- **Your own accounts**: Works with Claude, Codex or Grok accounts, API keys, or local models.
- **Spaces**: Separate spaces keep work and home bots, accounts and rules apart.

## Deployment Requirements

- Docker image: `ghcr.io/alexsergivan/kwnt` (amd64 and arm64), port 8799, persistent volume on `/data`
- Sign-in token via `KWNT_API_TOKEN` (16+ characters); if unset, kwant creates its own
- Documentation: https://kwant.si/docs/install
