---
id: nuktaqr
name: NuktaQR
description: 可自托管的动态二维码平台，提供托管落地页、扫码统计、批量打印排版和 Google Wallet 卡片。
tags:
  - AGPL-3.0
  - TypeScript
  - Next.js
  - PostgreSQL
  - Docker
category: 实用工具
website: 'https://qr.nzamuwe.com'
repo: 'https://github.com/princenzmw/nuktaqr'
---

NuktaQR 可生成静态和动态二维码。动态二维码指向一个短链接，因此二维码打印后，所有者仍可更改它跳转的地址或背后的托管页面。托管页面包括可下载 vCard 的电子名片、多链接个人主页、餐厅菜单、表单和活动门票。每次扫码都会经过短链接，短链接会记录哈希后的 IP、国家、设备、操作系统和浏览器。

二维码可导出为 PNG、SVG、EPS 和 PDF，也可导出带 3 毫米出血和裁切标记的 CMYK 印前 PDF。批量任务可生成打印排版页。电子名片可保存到 Google Wallet；Apple Wallet 卡片目前尚未签名。

## 部署要求

- Docker 与 Compose，或 Node.js 20+ 和 pnpm 9
- PostgreSQL
- 兼容 S3 的对象存储，例如本地的 RustFS 或 Cloudflare R2
- 用于短链接跳转 Worker 的 Cloudflare 账号，该 Worker 需在 Docker Compose 之外单独部署
- 可选：用于邮件的 Resend、用于缓存和限流的 Upstash Redis、Google Wallet 发行方凭据
