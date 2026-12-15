---
id: "bloodboy"
name: "Bloodboy"
description: "Browser app for keeping blood test records and charting biomarker trends over time."
tags:
  - "AGPL-3.0"
  - "TypeScript"
category: "Miscellaneous"
website: "https://bloodboy.report"
repo: "https://github.com/ashugaev/bloodboy-biomarkers-tracker"
---

Bloodboy keeps blood test records in the browser using IndexedDB and supports exporting local backups. Automatic extraction from PDFs sends report content to OpenAI using a key supplied by the user. Google Drive backup is optional.

## Self-hosting

Clone the repository, run `npm install` and `npm run build`, then serve the generated `dist/` directory from the root of a static web server. The application stores records in each user's browser.
