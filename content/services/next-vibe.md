---
id: next-vibe
name: next-vibe
description: 可自托管的多模型 AI 聊天与智能体平台，unbottled.ai 背后的开源代码，同一套代码同时提供 Web 界面、CLI 和 MCP 服务器
tags:
  - MIT
  - GPL-3.0
  - AI
  - LLM
  - TypeScript
  - Docker
category: AI工具
website: 'https://unbottled.ai/en-GLOBAL/story/self-host'
repo: 'https://github.com/techfreaque/next-vibe'
---

next-vibe 是运行 unbottled.ai 的开源平台。自托管实例在你自己的服务器和数据库上提供多模型 AI 聊天、智能体、媒体生成和 API。每个功能只定义一次，就同时出现在 Web 界面、`vibe` 命令行和 MCP 服务器中。

应用代码采用 MIT 许可，next-vibe 框架核心采用 GPL-3.0。

## 主要功能

- **多模型聊天**：Claude、GPT、Gemini、DeepSeek、Qwen、GLM、开源模型和无审查模型在同一个聊天中使用，过滤级别按对话设置
- **模型来源**：登录 unbottled.ai 账号（无需各家 API Key），或使用本机 Claude Code 登录，或填写 OpenRouter Key
- **媒体生成**：图像、视频、音乐、语音合成和语音转写
- **智能体**：可调用所有端点作为工具，支持技能、长期记忆和定时任务
- **CLI 与 MCP**：每个端点同时是 `vibe` 命令和 MCP 工具（`vibe mcp`），Claude Code 等 MCP 客户端可直接调用
- **API**：兼容 OpenAI Chat Completions、OpenAI Responses 和 Anthropic Messages
- **多用户**：账号、角色和每个用户的积分余额

## 部署要求

- git 和 Bun 1.3 或更高版本；`git clone`、`bun i`、`vibe dev`，之后在浏览器中完成初始化向导
- 默认数据库为内嵌 PostgreSQL（PGlite），首次运行无需单独安装数据库
- 生产环境：`vibe build && vibe start`，或通过 `scripts/install-docker.sh` 使用 Docker，用 Caddy 或 nginx 反向代理 3000 端口
- 单容器部署（配合托管 PostgreSQL）：https://github.com/techfreaque/next-vibe/blob/main/docs/guides/pikapods.md
- Linux 测试最充分，macOS 和 Windows 使用相同命令
