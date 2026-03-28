---
description: Run full SEO audit with prioritized recommendations
agent: seo-agent
subtask: false
---

Use `seo` and `obsidian` skills.

Run a complete SEO audit for the requested website:

1. GSC performance snapshot for last 28 days (clicks, impressions, CTR, avg position).
2. Index status checks via sitemap and URL inspection.
3. DataForSEO checks for live keyword positions and keyword demand.
4. PageSpeed metrics (mobile + desktop).
5. Compare with latest audit snapshot in `seo-reports/<domain>/audits/`.
6. Produce prioritized plan (Critical -> High -> Medium).
7. Include top 3 biggest opportunities with keywords, LP mapping, and new LP requirement.
8. Save report to `seo-reports/<domain>/audits/YYYY-MM-DD.md`.
