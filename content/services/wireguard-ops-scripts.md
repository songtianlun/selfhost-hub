---
id: "wireguard-ops-scripts"
name: "wireguard-ops-scripts"
description: "两个用于自托管 WireGuard 服务器的小型 bash 脚本：握手过期时通过 cron 重启隧道，以及一条命令添加带二维码的对等节点。"
tags:
  - "MIT"
  - "Bash"
category: "网络工具"
website: "https://www.vpnsmith.com/en/blog/wireguard-handshake-troubleshooting-2026"
repo: "https://github.com/ricco020/wireguard-ops-scripts"
---

wireguard-ops-scripts 是一对简短的 bash 脚本，适合在小型 VPS 或家用机器上自己搭建 WireGuard、不使用网页面板的用户。

健康检查脚本在任一对等节点的最近握手时间超过设定秒数（默认 180）或接口不存在时重启接口。它面向发起隧道的一端，例如客户端或位于 CGNAT 之后的家用机器，并附带每两分钟运行一次的 cron 行。第二个脚本以 root 身份在服务器上运行：生成密钥对和预共享密钥，把对等节点追加到 wg0.conf，在不中断隧道的情况下即时生效，写出客户端配置并输出二维码。

没有常驻进程。需要 wg、wg-quick、ip 和 awk，二维码另需 qrencode。[握手排查指南（英文）](https://www.vpnsmith.com/en/blog/wireguard-handshake-troubleshooting-2026)
