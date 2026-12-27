---
id: "wireguard-ops-scripts"
name: "wireguard-ops-scripts"
description: "Two short bash scripts for self-hosted WireGuard: restart a stale tunnel from cron when the handshake ages out, and add a peer with a QR code in one command."
tags:
  - "MIT"
  - "Bash"
category: "Remote Access"
website: "https://www.vpnsmith.com/en/blog/wireguard-handshake-troubleshooting-2026"
repo: "https://github.com/ricco020/wireguard-ops-scripts"
---

wireguard-ops-scripts is a pair of short bash scripts for people who run their own WireGuard setup on a small VPS or a home machine, without a web panel.

The health check restarts the interface when the most recent handshake of any peer is older than a set number of seconds (180 by default) or when the interface is missing. It targets the side that initiates the tunnel, such as a client or a home box behind CGNAT, and ships with a cron line that runs it every two minutes. The second script runs on the server as root: it generates a key pair and a preshared key, appends the peer to wg0.conf, applies it live without dropping the tunnel, writes the client config and prints a QR code.

There is no daemon. It needs wg, wg-quick, ip and awk, plus qrencode for the QR code. [Handshake troubleshooting guide](https://www.vpnsmith.com/en/blog/wireguard-handshake-troubleshooting-2026)
