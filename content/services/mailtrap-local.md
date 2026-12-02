---
id: mailtrap-local
name: Mailtrap Local
description: 面向开发环境的本地邮件沙盒。一个二进制文件即可捕获应用通过 SMTP 发出的所有邮件，并在网页界面和 JSON API 中查看。
tags:
  - MIT
  - 开发工具
  - 邮件
  - Go
  - Docker
category: 开发工具
website: 'https://docs.mailtrap.io/email-sandbox/local'
repo: 'https://github.com/mailtrap/mailtrap-local'
---

Mailtrap Local 运行在你自己的电脑上，捕获开发过程中应用发出的邮件，不会发送给真实收件人。SMTP、网页界面和 API 都在一个独立的 Go 二进制文件里，数据存储使用 SQLite。

## 主要功能

- **SMTP 捕获**：监听 `127.0.0.1:3535`，把应用的 SMTP 客户端指向它即可
- **网页界面**：位于 `127.0.0.1:3550`，可搜索已捕获的邮件，查看 HTML、纯文本、原始内容、邮件头和附件
- **JSON API**：同一端口提供 REST API，附 OpenAPI 3.1 规范
- **HTML 检查**：标出在主流邮件客户端中的 HTML 兼容性问题
- **工作流**：分类、将邮件转发到真实 SMTP 服务器、带签名的外发 Webhook
- **Sendmail 模式**：将二进制文件链接为 `sendmail`，即可捕获 PHP `mail()`、cron 和 mailx 发出的邮件

## 部署要求

- macOS 或 Linux（暂不支持 Windows）
- 可通过 Homebrew、Snap、Nix、Docker（`mailtrap/mailtrap-local`）或预编译二进制文件安装
- 默认单用户、仅限本机访问：没有账号和认证
- 文档：https://github.com/mailtrap/mailtrap-local#quick-start
