# seo-agent

<p align="center">
  <strong>Agent-based SEO analysis for any website</strong><br/>
  MCP-powered rankings, GSC insights, Core Web Vitals, and prioritized growth actions.
</p>

<p align="center">
  <img src="assets/hero.svg" alt="seo-agent hero" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/<OWNER>/<REPO>/stargazers">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/<OWNER>/<REPO>?style=for-the-badge" />
  </a>
  <a href="https://github.com/<OWNER>/<REPO>/network/members">
    <img alt="GitHub forks" src="https://img.shields.io/github/forks/<OWNER>/<REPO>?style=for-the-badge" />
  </a>
  <a href="https://github.com/<OWNER>/<REPO>/issues">
    <img alt="GitHub issues" src="https://img.shields.io/github/issues/<OWNER>/<REPO>?style=for-the-badge" />
  </a>
  <a href="https://github.com/<OWNER>/<REPO>/blob/main/LICENSE">
    <img alt="License" src="https://img.shields.io/github/license/<OWNER>/<REPO>?style=for-the-badge" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/<OWNER>/<REPO>/stargazers">Star</a>
  ·
  <a href="https://github.com/<OWNER>/<REPO>/fork">Fork</a>
  ·
  <a href="https://github.com/<OWNER>/<REPO>/issues">Report Issue</a>
  ·
  <a href="https://github.com/<OWNER>/<REPO>/issues/new">Request Feature</a>
</p>

> Replace `<OWNER>/<REPO>` after publishing to GitHub so badges/buttons resolve correctly.

## What this repo includes

- A primary SEO agent with production-ready analysis workflow
- Reusable SEO skill docs (technical, on-page, content, links, local, schema, keywords)
- Obsidian skill for snapshot-based reporting
- Ready-to-run command prompts for:
  - ranking checks
  - full SEO audits
  - PageSpeed/Core Web Vitals reviews

## How it works

<p align="center">
  <img src="assets/workflow.svg" alt="seo-agent workflow" width="100%" />
</p>

1. Define target website and market.
2. Pull MCP data from GSC, DataForSEO, and PageSpeed.
3. Compute ranking/performance deltas against latest snapshot.
4. Prioritize top 3 growth opportunities.
5. Output a concrete report with keyword + landing-page actions.

## Example output report

Want to see the expected result format?

- Template report: `examples/seo-report-example.md`
- Uses variables so you can drop in your own target:
  - `{{TARGET_DOMAIN}}`
  - `{{TARGET_URL}}`
  - `{{GSC_PROPERTY}}`
  - plus ranking/CWV/opportunity placeholders

## Folder structure

```text
.opencode/
  agents/
    seo-agent.md
  commands/
    ranking.md
    seo-audit.md
    pagespeed.md
  skills/
    seo/
      SKILL.md
      technical.md
      on-page.md
      content.md
      links.md
      schema.md
      keywords.md
      local.md
    obsidian/
      SKILL.md
  openwork.json
```

## Required MCPs

- `google-search-console`
- `dataforseo`
- `pagespeed`

### MCP server references (web)

The project is MCP-server agnostic, but these implementations are good starting points:

- Google Search Console MCP
  - https://github.com/surendranb/google-search-console-mcp
  - https://github.com/metehan777/google-search-console-mcp
- DataForSEO MCP (official)
  - https://dataforseo.com/model-context-protocol
  - https://github.com/dataforseo/mcp-server-typescript
  - https://dataforseo.com/help-center/setting-up-the-official-dataforseo-mcp-server-simple-guide
- PageSpeed MCP
  - https://github.com/PhialsBasement/Pagespeed-MCP-Server

Optional but recommended:
- `obsidian` CLI (`obsidian-cli`) for report storage/navigation.

## Quick start

1. Clone repo.
2. Open it in OpenCode/OpenWork.
3. Copy `.env.example` to `.env` and adjust defaults.
4. Ensure MCPs are connected and authenticated.
5. Start with one of these commands:
   - `/ranking`
   - `/seo-audit`
   - `/pagespeed`

## Default report convention

Reports are written under:

```text
seo-reports/<domain>/
  rankings/YYYY-MM-DD.md
  audits/YYYY-MM-DD.md
  pagespeed/YYYY-MM-DD.md
  keywords/<topic>-YYYY-MM-DD.md
  competitors/<domain>-YYYY-MM-DD.md
```

## Contributing

See `CONTRIBUTING.md` for contribution scope, checklist, and commit style.
