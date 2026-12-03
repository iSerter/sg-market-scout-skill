# SG Market Scout agent skill

An [agent skill](https://skills.sh) for [SG Market Scout](https://sagegrids.com/products/SG-Market-Scout), a desktop app for market research and competitor monitoring that keeps its results in a local database. The skill teaches a coding agent to connect to the app's local MCP server, read the project's product marketing context, and follow the app's competitor playbooks.

## Install

```bash
npx skills add iSerter/sg-market-scout-skill
```

To install it for one agent only, add `-a claude-code` (or another agent name).

You also need the app, with its MCP server on: **Settings › MCP › Enable**, then **Copy config** and run or paste it into your agent's MCP settings.

## What the agent can do with it

| Tool | What it returns |
| --- | --- |
| `get_project_status` | the newest run of each research op, datasets, routines, unseen changes, what waits for the user, next steps |
| `get_marketing_context` | the product marketing context (Markdown), in the format marketing skills read from `.agents/product-marketing.md` |
| `get_playbook` | `competitor_deep_dive`, `competitor_teardown`, `comparison_page_brief` |
| `query_keywords` | keyword rows with volume, CPC, difficulty, cluster and the provider the numbers came from |
| `get_company_profiles` | competitor positioning, pricing, features, strengths, weaknesses and sources |
| `list_findings` | gap analysis findings with evidence |
| `list_changes`, `get_change` | dated changes at monitored competitors, with field-by-field diffs |
| `list_datasets`, `query_dataset` | recipe datasets (pricing plans, posts…), latest or full history |

The server also lists its other read tools and, with Full access, tools that start research. Approving companies, site rules, limits, routines, sign-in and keys stay in the app.

## License

MIT
