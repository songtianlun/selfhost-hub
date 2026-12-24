---
id: proxy-workbench
name: Proxy Workbench
description: Finds free HTTP and SOCKS proxies, checks them against your site and serves the working ones through a rotating local gateway.
tags:
  - Python
  - Docker
  - AGPL-3.0
category: Proxy
website: 'https://davidvoitenko.github.io/proxy-workbench/'
repo: 'https://github.com/DavidVoitenko/proxy-workbench'
---

Proxy Workbench finds free HTTP, HTTPS and SOCKS proxies by itself, or takes them from your own file. It sends a real request through each one to the site you choose and keeps those that return the expected status code, text or JSON field. Failed proxies are listed with a reason, such as a TLS error, 403, 429 or a captcha page.

The Compose file starts three services: a checker that repeats its run on an interval, a local HTTP API, and a gateway that serves HTTP and SOCKS5 on one port and picks a working proxy per connection. Both ports are bound to loopback on the host and need a token. The gateway exposes Prometheus metrics.

The container has no browser interface. For a graphical interface, use the app for Windows, macOS, Linux or Android. [Docker guide](https://github.com/DavidVoitenko/proxy-workbench/blob/main/docs/automation/docker.md)
