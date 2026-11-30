---
id: "next-vibe"
name: "next-vibe"
description: "Self-hosted multi-model AI chat and agent platform, the open source code behind unbottled.ai, with web UI, CLI and MCP server from one codebase."
tags:
  - "MIT"
  - "GPL-3.0"
  - "TypeScript"
  - "Docker"
category: "Generative Artificial Intelligence (GenAI)"
website: "https://unbottled.ai/en-GLOBAL/story/self-host"
repo: "https://github.com/techfreaque/next-vibe"
#image: "/placeholder.svg?height=300&width=400"
---

next-vibe is the open source platform that runs unbottled.ai. A self-hosted instance gives you a multi-model AI chat with agents, media generation and an API, on your own server and database. Each feature is defined once and is available in the web UI, the `vibe` CLI and the MCP server at the same time.

The app code is MIT licensed; the next-vibe framework core is GPL-3.0.

## Key Features

- **Multi-model chat**: Claude, GPT, Gemini, DeepSeek, Qwen, GLM, open and uncensored models in one chat, with the filter level set per chat.
- **Model sources**: sign in with an unbottled.ai account (no provider keys), use a local Claude Code login, or add an OpenRouter key.
- **Media**: image, video, music, text to speech and transcription.
- **Agents**: tool calling over every endpoint, skills, persistent memories and scheduled tasks.
- **CLI and MCP**: every endpoint is also a `vibe` CLI command and an MCP tool (`vibe mcp`), so Claude Code and other MCP clients can call it.
- **API**: OpenAI Chat Completions, OpenAI Responses and Anthropic Messages compatible endpoints.
- **Multi-user**: accounts, roles and credit balances per user.

## Deployment Requirements

- git and Bun 1.3 or newer; `git clone`, `bun i`, `vibe dev`, then the setup wizard runs in the browser
- Default database is embedded PostgreSQL (PGlite), no separate database needed for a first run
- Production: `vibe build && vibe start`, or Docker via `scripts/install-docker.sh`, behind Caddy or nginx on port 3000
- Single-container deployment with a managed PostgreSQL database: https://github.com/techfreaque/next-vibe/blob/main/docs/guides/pikapods.md
- Linux gets the most testing; macOS and Windows use the same commands
