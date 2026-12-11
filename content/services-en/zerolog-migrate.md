---
id: "zerolog-migrate"
name: "ZeroLog Migrate"
description: "MIT-licensed VMware ESXi-to-Proxmox VE migration toolkit pairing a self-hostable WebAssembly planner with a local Rust runner and Docker container for cold and CBT warm migrations without proprietary VDDK."
tags:
  - "MIT"
  - "Rust"
  - "WebAssembly"
  - "Docker"
  - "Proxmox"
  - "Virtualization"
category: "Miscellaneous"
website: "https://zerolog.ch/migrate/"
repo: "https://github.com/ZerologCH/zerolog-migrate"
#image: "/placeholder.svg?height=300&width=400"
---

ZeroLog Migrate plans and executes VMware ESXi-to-Proxmox VE migrations on your own infrastructure without cloud dependencies, accounts, or proprietary VMware VDDK libraries. Both the static WebAssembly planner (`web/`) and the local Rust runner (`docker/Dockerfile`) can be built and self-hosted locally (a public static copy of the offline planner is also hosted at [zerolog.ch/migrate](https://zerolog.ch/migrate/)).

## Key Features

- **Offline WebAssembly Planner**: Parses RVTools XLSX/CSV exports and VMX files locally in a browser Web Worker for target mapping, N+1 cluster placement, and wave planning.
- **Local Rust Runner & CLI**: Runs cold and Changed Block Tracking (CBT) warm migrations via VMware SOAP/`HttpNfcLease` and `qemu-img` without bundling VDDK.
- **Crash-Safe State & Rollback**: Uses a SQLite WAL journal, SHA-256 verified VMDK backups, crash reconciliation, and phased rollback.
- **Explicit Compatibility Boundaries**: Lab-verified combinations (ESXi 6.7 U3 / 7.0 U3 / 8.0 U3 to Proxmox VE 7.4 / 8.4 / 9.3.1 across NFS, ZFS, and Ceph RBD) and unverified targets (such as real vCenter and PVE 6.x) are documented in [SUPPORT-MATRIX.md](https://github.com/ZerologCH/zerolog-migrate/blob/main/docs/compatibility/SUPPORT-MATRIX.md).

## Deployment Requirements

- Linux host or unprivileged multi-stage Docker container built locally from `docker/Dockerfile` (non-root UID 10001; no pre-built container registry image is published yet)
- Optional local static build of the WebAssembly planner (`wasm-pack` + `npm run build:offline` / `npm run build:runner` in `web/`)
- Network reachability from the runner to source ESXi hosts and target Proxmox VE nodes
- Documentation: https://github.com/ZerologCH/zerolog-migrate#readme
