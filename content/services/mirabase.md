---
id: mirabase
name: Mirabase
description: 面向 AI Agent 的自托管上下文服务器，提供版本化文件、关键词与语义搜索，以及标注来源的长期记忆。
tags:
  - TypeScript
  - Docker
  - MCP
  - Apache-2.0
category: AI工具
website: 'https://mirabase.io'
repo: 'https://github.com/mirabase/mirabase'
---

Mirabase 让多个 AI Agent 共用一个存放文件、知识和记忆的空间。Claude Code、Codex、Cursor 和其他 MCP 客户端读写同一批文件，每个 Agent 有自己的密钥和权限。应用可以通过 REST API 或 TypeScript、Python、Go SDK 接入。

## 主要功能

- **版本化文件**：文件的每次修改都保留为一个版本。
- **搜索**：按关键词和语义查找内容，向量模型在你自己的服务器上运行。
- **长期记忆**：从文件和对话中提取的记忆会标注来源版本和原句。
- **上下文包**：为每个任务把文件、段落和记忆整理成一份带引用、符合 token 预算的内容。
- **审批**：修改他人的文件时，可以先等人批准。

## 部署要求

- Docker，6 GiB 内存和 12 GB 可用磁盘，支持 x86-64 和 arm64。
- 首次启动会下载 610 MiB 的向量模型。
- 文件、版本和搜索不需要模型 API 密钥。提取记忆和生成回答需要语言模型，可以使用服务商密钥，也可以使用本地 Ollama 或其他兼容 OpenAI 的服务。

```bash
docker run -d --name mirabase -p 127.0.0.1:4010:4010 -v mirabase-data:/var/lib/mirabase mirabase/mirabase:0.11.8
```

也可以用 Docker Compose 或 Helm Chart 部署。[自托管文档](https://github.com/mirabase/mirabase/blob/main/docs/self-hosting.md)
