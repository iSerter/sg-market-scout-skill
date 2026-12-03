---
name: sg-market-scout
description: Use when the user has SG Market Scout (a local desktop app for market research and competitor monitoring) and wants marketing or competitor work grounded in its data, such as positioning, copy, competitor deep dives, teardowns, "X vs Y" pages, keyword or change questions. Connects to the app's local MCP server, reads the product marketing context and follows the app's playbooks. For generic advice with no Market Scout data, use other marketing skills.
license: MIT
metadata:
  version: 1.0.0
---

# SG Market Scout

SG Market Scout is a desktop app that keeps a project's market research in a local database: the project profile (products, ICPs, messaging), approved competitors and their profiles, keyword runs, gap findings, recipe datasets (pricing plans, posts) and a dated history of what changed at monitored competitors. Its MCP server lets you read that data. Use it as evidence; other skills supply the method.

## 1. Check the connection

Look for tools named like `list_projects` or `get_project_status` from a server called `sg-market-scout`.

If they are missing, the user needs to:
1. Open SG Market Scout. The server only runs while the app runs.
2. Turn it on in **Settings › MCP**, pick **Read only** or **Full**, and click **Copy config**.
3. For Claude Code, run the copied command. It looks like:

```bash
claude mcp add --transport http sg-market-scout http://127.0.0.1:8890/mcp --header "Authorization: Bearer <token>"
```

The token comes from the app. Never ask the user to paste it into the chat. Claude Desktop and other stdio clients use the JSON snippet the app copies instead.

## 2. Start every session the same way

1. `list_projects`: pick the project.
2. `get_project_status`: which research exists and how fresh it is, what waits for the user, and `suggestedNext`.
3. `get_marketing_context`: the product marketing context as Markdown. It is the format marketing skills expect in `.agents/product-marketing.md`. If the repo has no such file, offer to save this output there. Sections marked `_Unknown: ask the user_` are gaps: ask the user, don't fill them in.

## 3. Pick the playbook

For competitor or comparison work, call `get_playbook` and follow it step by step:

| Ask | Playbook |
| --- | --- |
| "Tell me everything about X", a battlecard | `competitor_deep_dive` |
| "How did X grow?", their strategy | `competitor_teardown` |
| "X vs Y" page, "X alternatives" page | `comparison_page_brief` |

For anything else, read what you need: `query_keywords`, `get_company_profiles`, `list_findings`, `list_changes` and `get_change`, `query_dataset`, `list_communities`. Results are paginated; pass `nextCursor` as `cursor`.

## 4. Evidence

- Cite the run id, change id or capture date behind every fact.
- Flag data older than 30 days.
- Never invent numbers, prices, quotes or reviews.
- Keep facts from web search apart from Market Scout data, with their URL and date.

## 5. Hard limits

These are the user's decisions in the app. No MCP tool does them, at any access level:
- approving companies;
- site rules, robots.txt and limits;
- turning routines on;
- signing in to accounts;
- the inbox (CAPTCHAs, pages to open by hand);
- API keys.

Tell the user when something waits for them there.

With **Full** access, you may also start research (`start_research`), run a recipe (`run_recipe`) or create a routine (created switched off). Ask the user first and say what it will do: it spends their AI and data-provider quota, and the app visits sites at a human pace under each site's rules. If no tool adds data, the user chose **Read only**.
