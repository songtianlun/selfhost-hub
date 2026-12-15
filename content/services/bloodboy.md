---
id: "bloodboy"
name: "Bloodboy"
description: "在浏览器中保存血液化验记录，并查看生物标志物随时间变化的趋势。"
tags:
  - "AGPL-3.0"
  - "TypeScript"
category: "实用工具"
website: "https://bloodboy.report"
repo: "https://github.com/ashugaev/bloodboy-biomarkers-tracker"
---

Bloodboy 使用 IndexedDB 将化验记录保存在浏览器中，并支持导出本地备份。自动提取 PDF 数据时，应用会使用用户提供的密钥将报告内容发送至 OpenAI。Google Drive 备份为可选功能。

## 自托管

克隆仓库后运行 `npm install` 和 `npm run build`，然后将生成的 `dist/` 目录部署到静态网站的根目录。化验记录保存在各用户的浏览器中。
