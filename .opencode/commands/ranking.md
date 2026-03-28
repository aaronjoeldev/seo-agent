---
description: Check current keyword rankings with device split and deltas
agent: seo-agent
subtask: false
---

Use `seo` and `obsidian` skills.

Run a full ranking check for the requested website:

1. Load top queries from Google Search Console for the last 90 days (sort by impressions).
2. Query live SERP positions in DataForSEO for mobile and desktop.
3. Load previous ranking snapshot from `seo-reports/<domain>/rankings/`.
4. Compute deltas and return:
   `Keyword | Pos. Mobile | Pos. Desktop | Delta Mobile | Delta Desktop | URL`.
5. Save report to `seo-reports/<domain>/rankings/YYYY-MM-DD.md`.
