![Orgalytics AI Insights for Google Search Console](.claude-plugin/icon.png)

# Orgalytics AI Insights for Google Search Console

<p>
  <img src="https://img.shields.io/badge/version-0.2.1-1d4ed8" alt="Version">
  <img src="https://img.shields.io/badge/MCP-compatible-0f8a5f" alt="MCP compatible">
  <img src="https://img.shields.io/badge/auth-OAuth-7c3aed" alt="OAuth">
  <img src="https://img.shields.io/badge/read--only-6b6e86" alt="Read-only">
</p>

Connect Claude to the **Google Search Console MCP server** (`https://mcp.orgalytics.ai/mcp`) so you can pull performance reports with previous-period comparison, find growth opportunities near page one, check keyword cannibalization, and review sitemaps and your store's GSC Action Center — right from Claude.

This plugin is a **client**: it only connects to the hosted MCP server. It does not change or redeploy any server code, so nothing in the existing GSC/app flow is affected.

Add it from the Claude plugin directory and connect your Google Search Console account when prompted. Details: https://mcp.orgalytics.ai/

The first time a tool runs, the OAuth consent page opens in your browser. See [First connection](#first-connection).

Ask Claude for an SEO report and the tools run in your conversation — findings appear inline, no dashboard needed.

## Contents

- [What's inside](#whats-inside)
- [MCP tools exposed by the server](#mcp-tools-exposed-by-the-server)
- [First connection](#first-connection)
- [Skills (model-invoked)](#skills-model-invoked)
- [Commands (slash commands)](#commands-slash-commands)
- [Agent](#agent)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)

## What's inside

```
google-search-console/
├── .claude-plugin/
│   ├── plugin.json              # Plugin manifest
│   └── marketplace.json         # Marketplace entry so the directory can list it
├── commands/                    # Guided workflows (one per task)
│   ├── report.md                # Performance report: search_analytics + compare_periods
│   ├── opportunities.md         # Growth opportunities: get_growth_opportunities + get_action_center
│   ├── cannibalization.md       # Cannibalization check: find_cannibalization
│   └── sitemaps.md              # Sitemap status: list_sitemaps
├── agents/
│   └── gsc-auditor.md           # Subagent that drives a full Search Console audit end to end
├── skills/                      # Model-invoked skills (auto-activate from natural language)
│   ├── seo-performance-report/  # Performance report with previous-period comparison
│   ├── growth-opportunities/    # Queries at positions 8-20, ranked by upside
│   ├── keyword-cannibalization-check/  # Queries split across multiple own URLs
│   ├── site-health/             # Connection, store setup, properties and sitemaps
│   └── report-format/           # Canonical answer shape (verdict + P1/P2/P3 + tool citations)
├── LICENSE                      # MIT
└── README.md
```

## MCP tools exposed by the server

| Tool | Use |
|------|-----|
| `whoami` | Tenant identity: platform, store, domain, scopes. |
| `store_info` | The store's GSC setup: name, connected domains, plan tier, Google token status. |
| `list_properties` | Search Console properties the connected Google account can access. |
| `list_sitemaps` | Submitted sitemaps with last-submitted dates and indexed counts. |
| `search_analytics` | Totals and top rows grouped by query or page, with CTR and position. |
| `compare_periods` | A date window vs the previous window of the same length. |
| `get_growth_opportunities` | Queries at positions 8-20 with real impressions, scored by upside. |
| `find_cannibalization` | Queries split across multiple own URLs, with a suggested owner. |
| `get_action_center` | Insight reports and site health from the Orgalytics dashboard. |

Each report renders as a single card: click, impression and CTR totals with period-over-period deltas, followed by a ranked table of top queries and pages.

Numbers in the sample report are design-document sample data, not live metrics.

## First connection

1. After adding the plugin, open Claude's connect screen and confirm the Orgalytics server is listed.
2. The first tool call opens the Orgalytics connect page in your browser.
3. Sign in with Google and approve the Search Console scopes.
4. Return to Claude — the tools now return live data.

Once connected, the server exposes 9 read-only tools: `whoami`, `store_info`, `list_properties`, `list_sitemaps`, `search_analytics`, `compare_periods`, `get_growth_opportunities`, `find_cannibalization` and `get_action_center`. If a tool returns 401, reconnect the server and complete the sign-in prompt.

## Skills (model-invoked)

Skills auto-activate from natural language:

- **SEO Performance Report** — totals with previous-period comparison, top queries and pages.
- **Growth Opportunities** — positions 8-20 with upside scoring, plus dashboard alerts.
- **Keyword Cannibalization Check** — queries split across multiple own URLs, with a primary-page recommendation.
- **Site Health** — connection, store setup, properties and sitemap coverage.

## What you can ask for

- A performance report for any date range — totals with period-over-period comparison.
- Growth opportunities ranked by likely impact.
- A keyword cannibalization check.
- Sitemap status.

## Agent

**gsc-auditor** — a subagent that drives a full Search Console audit end to end: connection check, performance vs previous period, growth opportunities, cannibalization, sitemaps and one prioritized action plan.

## Privacy

Read-only. The plugin and server read Search Console data for your connected property and never modify your site or your Search Console account. Your Google sign-in stays with the hosted server — nothing is stored in the plugin.

## Troubleshooting

- **401 from a tool** — reconnect the server and complete the sign-in prompt.
- **Empty data** — GSC data lags 1-2 days; pick a window ending at least 2 days ago.
- **Wrong property** — check the connected property in the Orgalytics dashboard, then re-ask.
