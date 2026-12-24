---
id: mirabase
name: Mirabase
description: Self-hosted context server for AI agents, with versioned files, search by words and by meaning, and long-term memory that cites its source.
tags:
  - TypeScript
  - Docker
  - MCP
  - Apache-2.0
category: Generative Artificial Intelligence (GenAI)
website: 'https://mirabase.io'
repo: 'https://github.com/mirabase/mirabase'
---

Mirabase gives several AI agents one shared space for files, knowledge and memory. Claude Code, Codex, Cursor and other MCP clients read and write the same files, and each agent has its own key and permissions. Applications connect over REST or with the TypeScript, Python and Go SDKs.

## Key Features

- **Versioned files**: every change to a file is kept as a version.
- **Search**: finds text by words and by meaning, with an embedding model that runs on your server.
- **Long-term memory**: memories extracted from files and conversations cite the source version and sentence.
- **Context packs**: for each task, one cited pack of files, passages and memories within a token budget.
- **Approval**: changes to other people's files can wait for a person to approve them.

## Deployment Requirements

- Docker with 6 GiB of memory and 12 GB of free disk, on x86-64 or arm64.
- The first start downloads a 610 MiB embedding model.
- Files, versions and search need no model API key. Memory extraction and written answers need a language model: a provider key, or a local Ollama or other OpenAI-compatible server.

```bash
docker run -d --name mirabase -p 127.0.0.1:4010:4010 -v mirabase-data:/var/lib/mirabase mirabase/mirabase:0.11.8
```

Docker Compose and a Helm chart are also available. [Self-hosting documentation](https://github.com/mirabase/mirabase/blob/main/docs/self-hosting.md)
