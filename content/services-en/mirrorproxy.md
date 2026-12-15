---
id: mirrorproxy
name: MirrorProxy
description: An on-demand proxy and cache for packages, container images, and GitHub release assets that developers and CI can access under one domain.
tags:
  - Rust
  - Docker
  - MIT
category: Software Development
website: 'https://sina.dev'
repo: 'https://github.com/inbjo/MirrorProxy'
updatedAt: '2026-12-14T00:00:00.000Z'
---

MirrorProxy lets workstations and CI runners pull Docker Hub images, npm and PyPI packages, Cargo dependencies, and GitHub release assets through one domain. It fetches content as clients request it and supports a size-limited disk cache, so operators can get started without syncing entire repositories.

Administrators can use the web console to monitor upstream health and traffic, configure failover, and assign access permissions and traffic quotas to users or teams. The CLI for Windows, macOS, and Linux lets users preview package manager configuration changes, back up their settings, and roll them back.

Deploy with Docker Compose or a Linux binary. The server uses SQLite for persistent data. [Deployment guide](https://github.com/inbjo/MirrorProxy/wiki/Deployment)
