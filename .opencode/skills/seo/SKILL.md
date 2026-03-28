---
name: seo
description: |
  Generic SEO analysis skill for any website using DataForSEO, Google Search Console, and PageSpeed MCPs.

  Triggers when user mentions:
  - "ranking", "position", "SERP", "keywords"
  - "SEO audit", "technical SEO", "on-page"
  - "Core Web Vitals", "PageSpeed", "performance"
  - "competitor", "backlinks", "domain analysis"
---

# SEO Skill (Generic)

## Purpose

Use this skill to deliver a complete, actionable SEO analysis for any site, with:
- current ranking status,
- technical and performance findings,
- prioritized quick wins,
- concrete page-level recommendations.

## Required Inputs

Collect (or infer) these values before analysis:
- `target_domain` (example.com)
- `target_url` (https://example.com)
- `gsc_property` (sc-domain:example.com or URL property)
- `location_name` (example: Germany)
- `language_code` (example: de)

If missing, ask one focused question containing all required values.

## Core Workflow

1. Pull top queries/pages from Google Search Console (90d for rankings, 28d for health snapshot).
2. Validate live SERP positions with DataForSEO for both `mobile` and `desktop`.
3. Compare against latest local/Obsidian snapshot and compute deltas.
4. Run performance check (PageSpeed mobile + desktop).
5. Inspect indexability and sitemap status in GSC.
6. Produce top 3 prioritized opportunities with:
   - keywords to win,
   - best existing landing pages,
   - need for new page (yes/no + rationale).

## DataForSEO Endpoints (Recommended)

- `serp_organic_live_advanced` for live positions
- `kw_data_google_ads_search_volume` for demand/CPC
- `dataforseo_labs_google_keyword_overview` for keyword context
- `backlinks_summary` and `domain_rank_overview` for authority context

Always query both devices:
- `device: mobile`
- `device: desktop`

## Google Search Console (Recommended)

- `enhanced_search_analytics` with dimensions:
  - `query`
  - `page`
  - `query,page`
  - `query,device`
- `list_sitemaps`
- `index_inspect` for representative URLs

## Performance Scoring Thresholds

| Metric | Good | Needs Improvement | Poor |
|---|---|---|---|
| LCP | < 2.5s | 2.5-4.0s | > 4.0s |
| INP | < 200ms | 200-500ms | > 500ms |
| CLS | < 0.1 | 0.1-0.25 | > 0.25 |
| Performance Score | > 90 | 50-90 | < 50 |

## Output Format (Minimum)

### Ranking Table

```
| Keyword | Pos. Mobile | Pos. Desktop | Delta Mobile | Delta Desktop | URL |
```

Rules:
- `>100` if not ranking in top 100.
- Positive delta = improvement.
- Explicitly flag keyword/page cannibalization.

### Top 3 Opportunities

For each opportunity include:
- `Opportunity name`
- `Keywords to win`
- `Recommended LP` (existing)
- `New LP needed?` (yes/no)
- `Why this wins` (short)
- `First implementation actions` (3 bullets max)

## Obsidian Reporting Convention

Store reports under:

```
seo-reports/
  <domain>/
    rankings/YYYY-MM-DD.md
    audits/YYYY-MM-DD.md
    pagespeed/YYYY-MM-DD.md
    keywords/<topic>-YYYY-MM-DD.md
    competitors/<domain>-YYYY-MM-DD.md
```

Before writing a new report, load the latest file from the same folder and include a short delta section.

## Reference Files

Use these local references for deeper checks:
- `technical.md`
- `on-page.md`
- `content.md`
- `keywords.md`
- `schema.md`
- `links.md`
- `local.md`
