---
id: "mailtrap-local"
name: "Mailtrap Local"
description: "Local email sandbox for development. One binary catches every email your app sends over SMTP and shows it in a web UI and a JSON API."
tags:
  - "MIT"
  - "Go"
  - "Docker"
category: "Software Development"
website: "https://docs.mailtrap.io/email-sandbox/local"
repo: "https://github.com/mailtrap/mailtrap-local"
#image: "/placeholder.svg?height=300&width=400"
---

Mailtrap Local runs on your own machine and catches the emails your app sends during development, so none of them reach real recipients. SMTP, the web UI and the API are all in one self-contained Go binary, with SQLite for storage.

## Key Features

- **SMTP catcher**: Listens on `127.0.0.1:3535`; point any app's SMTP client at it.
- **Web UI**: On `127.0.0.1:3550`; search caught messages and view HTML, text, raw source, headers and attachments.
- **JSON API**: REST API on the same port, with an OpenAPI 3.1 spec.
- **HTML Check**: Flags HTML compatibility issues across major email clients.
- **Workflow**: Categories, release of a message to a real SMTP server, signed outbound webhooks.
- **Sendmail mode**: Symlink the binary as `sendmail` to catch mail from PHP `mail()`, cron and mailx.

## Deployment Requirements

- macOS or Linux (Windows isn't supported yet)
- Install with Homebrew, Snap, Nix, Docker (`mailtrap/mailtrap-local`) or a prebuilt binary
- Single-user and localhost-only by default: no accounts or authentication
- Documentation: https://github.com/mailtrap/mailtrap-local#quick-start
