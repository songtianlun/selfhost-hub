---
id: "aisix"
name: "AISIX"
description: "Self-hosted AI gateway that routes model requests and limits which MCP tools each caller key can use."
tags:
  - "Apache-2.0"
  - "Rust"
  - "Docker"
category: "Generative Artificial Intelligence (GenAI)"
website: "https://api7.ai/ai-gateway"
repo: "https://github.com/api7/aisix"
---

Run AISIX as a standalone gateway with a local resources file. Configure the upstream models and give each client a caller key with access to the models and tools it needs. Clients can use an OpenAI-compatible endpoint without storing the upstream provider credentials.
