# KitScout MCP server

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-dev.kitscout%2Fkitscout-17332D)](https://registry.modelcontextprotocol.io/v0/servers?search=dev.kitscout)
[![Endpoint](https://img.shields.io/badge/endpoint-mcp.kitscout.dev%2Fmcp-E9B824)](https://kitscout.dev/mcp)
[![KitScout MCP connector](https://glama.ai/mcp/connectors/dev.kitscout/kitscout/badges/score.svg)](https://glama.ai/mcp/connectors/dev.kitscout/kitscout)
[![License: MIT](https://img.shields.io/badge/license-MIT-4D6A86)](LICENSE)
[![KitScout check](https://mcp.kitscout.dev/badge?tool=https%3A%2F%2Fmcp.kitscout.dev%2Fmcp)](https://kitscout.dev/t/view?c=ai-agents&id=mcp:dev.kitscout/kitscout)

**Check AI agent tools before you install them.** Your agent finds MCP servers, Agent Skills and Claude Code plugins on the web; KitScout tells it which ones are deprecated, abandoned, unofficial, renamed or down, and what to use instead. Backed by an index of more than 100,000 tools (live count on [kitscout.dev](https://kitscout.dev)) with publisher identity, GitHub activity and a daily live check of every remote MCP server.

![check_tools output: one tool to avoid, one caution with an official alternative, two ok](https://raw.githubusercontent.com/kitscout-dev/kitscout-plugin/main/assets/check-tools-demo.png)

> Using Claude Code? The **[KitScout plugin](https://github.com/kitscout-dev/kitscout-plugin)** adds this server, skills that tell your agent when to look for a tool and to check it first, and a daily check of the tools you already have. Start there.

## Connect

Endpoint: `https://mcp.kitscout.dev/mcp` (Streamable HTTP, free for personal use, no sign-up or API key, read-only)

| Client | How |
|---|---|
| Claude Code | `claude mcp add --transport http kitscout https://mcp.kitscout.dev/mcp` |
| Claude app / claude.ai | [Open KitScout in Claude](https://claude.ai/directory/connectors/kitscout) and click Connect |
| ChatGPT | [Open KitScout in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b1a24a9cba4819180c0f70ebfe0f4b7) and install it (on Business, Enterprise or Edu, a workspace admin may have to allow it first) |
| Codex | open Plugins (`/plugins` in the CLI) and install KitScout, or `codex mcp add kitscout --url https://mcp.kitscout.dev/mcp` |
| Cursor, VS Code, others | add a remote (HTTP) MCP server with that URL. Step-by-step: https://kitscout.dev/mcp |

## Tools

| Tool | What it does |
|---|---|
| `check_tools(tools)` | **Verify up to 5 candidates** (GitHub URLs, npm/PyPI ids, remote MCP URLs or names): made by the product's own company? deprecated, archived or renamed? last code change, stars, does the remote server answer *right now*, where your data goes → verdict `ok` / `caution` / `avoid` plus official or better-maintained alternatives. |
| `search_tools(query, type?, only_verified?, only_live?, only_free_to_try?, only_browser_callable?, check_top?, limit?)` | Ranked search across MCP servers, skills and plugins. Badges: `first_party` (made by the product's maker), `verified_publisher`, `live`, `free_to_try` (worked without an API key). `check_top` also runs `check_tools` on the first results. |
| `get_tool(name)` | Full details for one tool, including the actual tool list a remote server exposes and a ready-to-paste connect/install line. |
| `list_categories()` | All categories with tool counts. |

A free account adds My tools: what is installed in your AI apps and the state of each, on one page. Personal use is free; use at work (for an employer or a client) needs Pro: https://kitscout.dev/pricing

Try: *"Is `@modelcontextprotocol/server-postgres` still OK to install?"* or *"I want a Slack message whenever a Jira issue is closed. Find and check tools for each step with KitScout."*

## Stack guard endpoint

`POST https://mcp.kitscout.dev/stack` with `{"tools": ["npm:pkg", "pypi:pkg", "https://server/mcp", "plugin:name@marketplace"]}` (max 10) returns a verdict per installed tool from KitScout's daily data (archived, npm deprecation, abandoned, remote down). Used by the [KitScout Claude Code plugin](https://github.com/kitscout-dev/kitscout-plugin) at session start. `POST /health` takes opt-in anonymous "did it start" reports.

## Privacy

We keep a log of calls to learn which tools agents need: time (to the second), country code, client app name and version, what was searched or checked, and the names of the results. To tell programs from people in aggregate, each row also has two daily one-way hashes (they link nothing across days and cannot be turned back into an address), the public network number, the protocol version, whether the request was signed, and the response time. No IP addresses, account names, session ids or anything from your files. The full list: https://kitscout.dev/privacy

## Source

`worker.js` and `schema.sql` are a copy from 2026-11-22, kept for reference. The live endpoint runs a much newer version, so where the copy and this page differ, this page is right: for example, the free API keys in the copy are no longer offered (no key is needed), and the call log now holds the fields listed under Privacy. What stayed the same: a Cloudflare Worker that reads the static index published on kitscout.dev and makes live calls for `check_tools`. How verdicts are reached today: https://kitscout.dev/how-we-check. `server.json` is the current MCP Registry entry.

Wrong verdict or missing tool? Open an issue or email contact@kitscout.dev. License: MIT
