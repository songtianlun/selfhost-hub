---
id: motsell-compose-check
name: MOTSELL Compose Check
description: Offline Docker Compose migration checklist and normalized JSON comparison CLI for catching volume and config drift before moving hosts.
tags:
  - MIT
  - TypeScript
  - Nodejs
  - Docker
category: "Software Development"
website: 'https://motsell.com/tools/motsell-compose-check-en.html'
repo: 'https://github.com/motsell/compose-check'
---

MOTSELL Compose Check inspects a `docker compose config --format json` snapshot offline before you move containers to a new server, rename a Compose project, or split a stack.

When a stack moves to a directory with a different name, Docker Compose derives a different physical volume and network prefix even when `compose.yml` is unchanged. Compose Check flags implicit volume and network naming drift, bind-mount path mismatches, build contexts, restart policies, and port changes across source and destination snapshots without sending files over the network.

## Usage

- **CLI (`@motsell/compose-check` `v0.2.1`):** Run `npx -y @motsell/compose-check --file ./source.json --compare ./destination.json --json` with Node.js 22+ (`--file` checks a single snapshot; strip secrets from JSON copies beforehand).
- **Browser tool & GitHub Action:** Works locally in a standalone browser page and in CI workflows (`uses: motsell/compose-check@v0.2.1`).
- **Telemetry:** None; reads only authorized local files. [Usage guide](https://github.com/motsell/compose-check#readme)
