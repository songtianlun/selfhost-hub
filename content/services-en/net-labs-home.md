---
id: net-labs-home
name: Net Labs Home
description: DNS filter for the whole home network, with blocked services, hours and safe search per device.
tags:
  - C#
  - Docker
  - GPL-3.0
category: DNS
website: 'https://protagonistlabs.app/netlabs-home/?utm_source=selfhost-hub&utm_medium=listing&utm_campaign=growth-2026-12'
repo: 'https://github.com/limburatorul/netlabs-home'
---

Net Labs Home is a small DNS server for the home. Point the router at it, and ads, trackers and the services you choose get no answer on any device, with nothing installed on them.

It reads filter lists in AdGuard's syntax, hosts files and plain domain lists. 67 services (YouTube, TikTok, Roblox and others) can each be switched off, and profiles give a group of devices or a single one its own blocked services, hours without internet and safe search. A dashboard shows which device asked for what.

It runs with Docker, on Linux (x86-64 or 64-bit ARM, Raspberry Pi 3 or newer), on Windows 10 and later and on macOS. There is no account and no telemetry. Set the password as soon as it starts: until then anyone on the network can. [Docker command](https://github.com/limburatorul/netlabs-home#readme)
