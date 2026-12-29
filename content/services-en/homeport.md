---
id: homeport
name: Homeport
description: Dashboard for home servers that also installs, updates, backs up and moves Docker containers.
tags:
  - AGPL-3.0
  - Docker
  - Nodejs
category: Personal Dashboards
website: 'https://protagonistlabs.app/homeport/?utm_source=selfhost-hub&utm_medium=listing&utm_campaign=growth-2026-12'
repo: 'https://github.com/limburatorul/homeport'
---

Homeport shows a tile for every app you run, on every server you have, and manages the Docker containers behind them from the same page, with no YAML to write.

An app is backed up before its update, so the old version can be put back with the data it had. Backups run every day or on demand, and can be restored on another server. Dragging an app onto another server moves it there with its settings and files. Every app can have its own HTTPS name, with a free DuckDNS name or a domain at Cloudflare, and no port opened on the router. The store has over 550 apps from four community stores in the CasaOS format, and pasted Compose files work too.

It runs as one container on a Linux server with Docker, on 64-bit x86. An ARM image is built too, but has not been tried yet. There is no account and no telemetry. It needs the Docker socket, which gives it full rights on the server, so keep its port off the internet; changes ask for the password chosen at install. [Docker command](https://github.com/limburatorul/homeport#install) · [Demo](https://protagonistlabs.app/homeport/demo/)
