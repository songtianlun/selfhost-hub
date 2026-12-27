---
id: backupgrid
name: BackupGrid
description: Zero-dependency single-container self-hosted backup audit monitor (Node.js 24 + SQLite) with built-in SMTP report parsing and silent 0 KB failure detection.
tags:
  - Node.js
  - SQLite
  - Docker
  - MIT
category: Status / Uptime pages
website: 'https://maffiay.github.io/backupgrid/'
repo: 'https://github.com/Maffiay/backupgrid'
---

BackupGrid is a zero-dependency, single-container self-hosted backup audit grid built on Node.js 24 and native `node:sqlite` (with WAL-safe online `backupgrid snapshot`).

It runs an embedded SMTP sink (`:2525`) alongside HTTP webhooks and S3/R2 manifest checks to ingest completion reports from Veeam, Proxmox VE/PBS, Synology Hyper Backup, TrueNAS, Duplicati, Restic, Borg, Kopia, and `pg_dump`, flagging silent `exit 0` archive size drops on a 30-day Client x Host x Job compliance heatmap.
