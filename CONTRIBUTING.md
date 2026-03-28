# Contributing

Thanks for contributing to `seo-agent`.

## Scope

This repository focuses on agent-based SEO analysis workflows powered by MCP integrations.
Please keep contributions aligned with:

- reproducible analysis flows,
- actionable SEO recommendations,
- generic (non-project-specific) defaults.

## Development guidelines

1. Keep skills and commands website-agnostic by default.
2. Prefer small, composable changes over large rewrites.
3. When changing workflow behavior, update docs in the same PR.
4. Do not commit secrets, API keys, account IDs, or private reports.

## Recommended change areas

- `.opencode/agents/` for agent behavior
- `.opencode/commands/` for runnable command workflows
- `.opencode/skills/` for reusable domain knowledge
- `README.md` for setup and usage updates

## Pull request checklist

- [ ] Change is generic and not tied to a single business/site
- [ ] Related docs are updated
- [ ] No secrets or private data included
- [ ] Paths and examples are valid

## Commit style

Use Conventional Commits where possible.

Examples:

- `feat(agent): add generic SEO audit workflow`
- `docs(readme): clarify MCP setup and quickstart`
- `chore(skills): refine ranking output template`
