---
id: nuktaqr
name: NuktaQR
description: Self-hostable dynamic QR code platform with hosted landing pages, scan analytics, bulk print sheets, and Google Wallet passes.
tags:
  - AGPL-3.0
  - TypeScript
  - Next.js
  - PostgreSQL
  - Docker
category: "URL Shorteners"
website: 'https://qr.nzamuwe.com'
repo: 'https://github.com/princenzmw/nuktaqr'
---

NuktaQR creates static and dynamic QR codes. A dynamic code points at a short link, so the owner can change where it leads, or the hosted page behind it, after the code is printed. Hosted pages include digital business cards with vCard download, link-in-bio pages, restaurant menus, forms, and event tickets. Each scan goes through the short link, which records a hashed IP, country, device, OS, and browser.

Codes export as PNG, SVG, EPS, and PDF, with an optional CMYK prepress PDF that adds 3 mm bleed and crop marks. Bulk jobs produce print sheets. Digital business cards can be saved to Google Wallet; Apple Wallet passes are not signed yet.

## Deployment Requirements

- Docker with Compose, or Node.js 20+ and pnpm 9
- PostgreSQL
- S3-compatible storage, such as RustFS locally or Cloudflare R2
- A Cloudflare account for the short-link redirect Worker, which is deployed separately from the Docker Compose setup
- Optional: Resend for email, Upstash Redis for caching and rate limiting, Google Wallet issuer credentials
