---
title: "MCP for SEO: Connect Claude to Google Search Console"
description: "How to connect Google Search Console to Claude with an MCP server: step-by-step setup for Claude Desktop and Claude Code, read-only safety and prompts."
slug: "mcp-for-seo"
date: "2026-11-24"
updated: "2026-12-29"
topic: "SEO"
pillar: false
draft: false
image: "/images/posts/mcp-for-seo.webp"
faqs:
  - q: "How do I connect Google Search Console to Claude?"
    a: "Create a Desktop app OAuth client in Google Cloud with the Search Console API turned on, install an MCP server such as mcp-gsc in Claude Desktop or Claude Code, then ask Claude to list your Search Console properties."
  - q: "What is MCP in SEO?"
    a: "MCP in SEO means connecting an AI assistant such as Claude to SEO data sources, like Google Search Console, through an MCP server. You can then ask questions about your search data in plain English."
  - q: "Can I connect Search Console to Claude Code?"
    a: "Yes. Add the server with the claude mcp add command, pass the path to your OAuth client file as an environment variable, then run /mcp inside Claude Code to check that it connected."
  - q: "Does a local Search Console MCP server work on claude.ai in the browser?"
    a: "No. The mcp-gsc README says the local server runs on your machine and works in the Claude Desktop app, not in the claude.ai browser interface."
  - q: "Is a Search Console MCP server safe?"
    a: "It can be, with read-only access. Google offers a read-only API scope, and mcp-gsc is read-only by default. Review any third-party server's code before you authorize it."
  - q: "Can Claude see AI Overviews data from Search Console?"
    a: "Partly. Search Console now reports AI Overviews and AI Mode clicks and impressions by page, country, device and date, without queries or positions. Version 0.6.0 of mcp-gsc can pull that data."
  - q: "How many rows can Claude pull from Search Console?"
    a: "The Search Console API returns up to 25,000 rows per request and only the top rows, not every row. Large sites may see different long-tail totals than the UI."
---

## Key takeaways

- To connect Google Search Console to Claude, you create a Google Cloud OAuth client, install a Search Console MCP server in Claude Desktop or Claude Code, and ask Claude to list your properties to test it.
- MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems ([MCP docs](https://modelcontextprotocol.io/introduction)). Anthropic introduced it on November 25, 2024 ([Anthropic](https://www.anthropic.com/news/model-context-protocol)).
- One open-source server, mcp-gsc (published on PyPI as mcp-search-console), reached version 0.6.0 on December 9, 2026 ([PyPI](https://pypi.org/project/mcp-search-console/)). Claude Desktop users can install it from a one-click `.mcpb` file ([mcp-gsc README](https://raw.githubusercontent.com/aminforou/mcp-gsc/HEAD/README.md)).
- Start read-only. Google offers a read-only scope, `webmasters.readonly`, separate from the read/write `webmasters` scope ([Google](https://developers.google.com/webmaster-tools/v1/how-tos/authorizing)). mcp-gsc requests the read-only scope by default.
- A local MCP server works in the Claude Desktop app and Claude Code, not in claude.ai in a browser ([mcp-gsc README](https://raw.githubusercontent.com/aminforou/mcp-gsc/HEAD/README.md)).
- The Search Console API returns top rows, not every row, and caps a request at 25,000 rows ([Google](https://developers.google.com/webmaster-tools/v1/searchanalytics/query)). Check any number you plan to act on against the Search Console interface.

You can connect Google Search Console to Claude with an MCP server, a small program that gives Claude permissioned access to your Search Console data. After that, you ask Claude which queries lost clicks last week, and it pulls the data itself instead of you exporting CSVs and pasting them into a chat.

This guide explains what MCP is and what it is good for in SEO work. It then walks through the setup step by step for Claude Desktop and Claude Code, the safety settings to use, the prompts that work, and where the setup falls short.

## What is MCP?

MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems ([MCP docs](https://modelcontextprotocol.io/introduction)). An MCP server sits between an AI app and a tool, such as Search Console, and exposes a set of actions the AI can call.

Anthropic introduced MCP on November 25, 2024. The company describes it as an open standard for connecting AI assistants to the systems where data lives ([Anthropic](https://www.anthropic.com/news/model-context-protocol)). For a plain-language version, see the "What is MCP?" answer on my [AI automation page](/services/ai-automation/).

## What can an MCP server do for SEO?

An MCP server turns your SEO data into something you can question in plain English. With Search Console connected, Claude can pull performance data, compare periods and inspect URLs on request.

Useful jobs for it:

- **Weekly movers.** Compare the last 7 days to the previous 7 and list the queries and pages that gained or lost the most.
- **Striking-distance queries.** Find queries ranking in positions 8 to 20 with high impressions and low CTR.
- **Page-level diagnosis.** Show every query a single URL ranks for, with clicks and position.
- **Indexing checks.** Run URL inspection on a list of new pages and report which are not indexed yet.
- **Sitemap review.** List submitted sitemaps and any errors.

None of this is new data. MCP removes the export, filter and paste steps between you and the answer.

## How do you connect Google Search Console to Claude?

Create Google API credentials, install a Search Console MCP server in Claude Desktop or Claude Code, and test it by asking Claude to list your properties. The steps below follow the mcp-gsc README ([mcp-gsc README](https://raw.githubusercontent.com/aminforou/mcp-gsc/HEAD/README.md)). Check it before you start, since setup details change between versions.

### 1. Pick a server

Several open-source Search Console servers are listed on [mcpservers.org](https://mcpservers.org/servers/aminforou/mcp-gsc). This guide uses **mcp-gsc** by Amin Foroutan, published on PyPI as **mcp-search-console**. It is MIT licensed, needs Python 3.11 or newer, and its latest release is 0.6.0 from December 9, 2026 ([PyPI](https://pypi.org/project/mcp-search-console/)).

Its README lists tools including `list_properties`, `get_search_analytics`, `compare_search_periods`, `get_search_by_page_query`, `inspect_url_enhanced`, `batch_url_inspection`, `check_indexing_issues`, `get_sitemaps` and, new in 0.6.0, `get_ai_performance`.

### 2. Create Google API credentials

The README offers two ways to authenticate:

| Option | Best for | How it works |
| --- | --- | --- |
| OAuth (recommended in the README) | One person using their own Google account | You create a Desktop app OAuth client in Google Cloud and point the server at its JSON file |
| Service account | Automation or team use | You add the service account's email to the Search Console property, and the server uses its key file |

For OAuth, the README's steps are:

1. In [Google Cloud Console](https://console.cloud.google.com/), create or select a project.
2. Enable the Search Console API for that project.
3. Under Credentials, choose Create Credentials, then **OAuth client ID**.
4. Configure the OAuth consent screen, select **Desktop app** and click Create.
5. Download the JSON file and save it somewhere permanent, such as `~/Documents/client_secrets.json`.

For the service account route, the README says to add the account's email to the property under Settings, Users and permissions, with "Full access".

### 3. Install it in Claude Desktop

Claude Desktop has two install paths in the README:

- **One-click install.** Download the `mcp-search-console-<version>.mcpb` file from the project's latest GitHub release and double-click it, or drag it into Claude Desktop under Settings, Extensions. In the install dialog, choose your OAuth client file and leave "Allow add/delete tools" off. Claude Desktop installs the Python dependencies for you.
- **uvx and a config file.** Install `uv`, the Python tool that provides `uvx`, then add the server to `~/Library/Application Support/Claude/claude_desktop_config.json` on a Mac.

The config entry for OAuth looks like this, per the README:

```json
{
  "mcpServers": {
    "gscServer": {
      "command": "/FULL/PATH/TO/uvx",
      "args": ["mcp-search-console"],
      "env": {
        "GSC_OAUTH_CLIENT_SECRETS_FILE": "/full/path/to/client_secrets.json"
      }
    }
  }
}
```

For a service account, swap that variable for `GSC_CREDENTIALS_PATH` and add `"GSC_SKIP_OAUTH": "true"`. Run `which uvx` in Terminal to find the full path. The README explains that desktop apps do not read your shell config, so a bare `uvx` can fail with a `spawn uvx ENOENT` error.

### 4. Or add it to Claude Code

Claude Code adds MCP servers from the terminal with `claude mcp add` ([Claude Code docs](https://code.claude.com/docs/en/mcp)). For mcp-gsc with OAuth, that becomes:

```bash
claude mcp add --env GSC_OAUTH_CLIENT_SECRETS_FILE=/full/path/to/client_secrets.json \
  --transport stdio gscServer -- uvx mcp-search-console
```

Keep `--transport stdio` between `--env` and the server name. The Claude Code docs say the CLI otherwise reads the name as another environment variable and rejects it. The command saves the server to your local scope by default. Add `--scope user` to use it in every project. Run `claude mcp list` in the terminal, or `/mcp` inside Claude Code, to check that it connected.

### 5. Restart and test

Fully quit Claude Desktop and reopen it, as the README instructs. Closing the window is not enough. Then ask Claude: "List my GSC properties." If it returns them, the connection works. The first time, a browser window opens for the Google sign-in. If nothing comes back, the README suggests asking Claude to "call get_capabilities", which reports the auth status and the error.

A local server like this runs on your computer. The README says it works in the Claude Desktop app, not in the claude.ai browser interface.

## How do you keep a Search Console MCP server safe?

Keep the server read-only unless you have a specific reason to write. Google's API has a read-only scope, `webmasters.readonly`, and a read/write scope, `webmasters` ([Google](https://developers.google.com/webmaster-tools/v1/how-tos/authorizing)).

The mcp-gsc README says the server is read-only by default: it requests `webmasters.readonly` and disables every tool that changes Search Console. Two settings open that up. `GSC_ALLOW_WRITE` enables sitemap submission, and `GSC_ALLOW_DESTRUCTIVE` enables adding and deleting sites and deleting sitemaps. Both default to false ([mcp-gsc README](https://raw.githubusercontent.com/aminforou/mcp-gsc/HEAD/README.md)).

Three more habits:

- **Use your own account for personal work.** OAuth keeps access tied to you and revocable from your Google account.
- **Scope service accounts to the properties they need.** Add the service account only to the sites in the project.
- **Mind the quotas.** Search Analytics allows 1,200 queries per minute per site and per user. URL inspection allows 2,000 queries per day per site ([Google](https://developers.google.com/webmaster-tools/limits)). A bulk inspection request can hit that ceiling.

## Which prompts work best?

Specific prompts with a date range, a metric and a threshold work best. Vague prompts get vague summaries.

| Goal | Prompt |
| --- | --- |
| Weekly movers | "Compare the last 7 days to the previous 7 days for my site. List the 10 queries with the largest click change and the 10 pages with the largest impression change." |
| Striking distance | "Find queries from the last 28 days with average position between 8 and 20 and more than 100 impressions. Sort by impressions." |
| Page diagnosis | "For this URL, list every query from the last 3 months with clicks, impressions, CTR and position." |
| Indexing | "Inspect these 10 URLs and tell me which are not indexed and why." |
| Cannibalization | "Find queries where two or more of my pages each got impressions in the last 28 days." |
| AI features | "Show clicks and impressions from AI Overviews and AI Mode by page for the last 28 days, next to the overall totals." |

Ask Claude to show the raw rows behind any summary. That makes errors easy to spot.

## Where does MCP fall short for SEO?

MCP gives Claude the same data you see in Search Console, with the same limits. It does not fill gaps in that data, and it does not check its own arithmetic.

- **The API returns top rows.** Google says the API does not guarantee all data rows, only top ones, and a single request returns at most 25,000 rows ([Google](https://developers.google.com/webmaster-tools/v1/searchanalytics/query)). Long-tail totals from the API can differ from the UI.
- **AI feature data has no queries.** Search Console's Generative AI performance report covers AI Overviews and AI Mode, with pages, countries, dates and devices but no query dimension. Google says it rolled the report out to all properties as of August 31, 2026 ([Google](https://support.google.com/webmasters/answer/16984139)). The mcp-gsc README adds that Google's AI data starts on May 18, 2026, without queries or positions. To see which AI answers name you, use a separate [AI citation check](/blog/how-to-check-ai-citations/).
- **Fresh data moves.** mcp-gsc lets you choose between all data, which matches the dashboard, and final data, which lags by 2 to 3 days ([mcp-gsc README](https://raw.githubusercontent.com/aminforou/mcp-gsc/HEAD/README.md)). Recent days can change after you pull them.
- **Setup takes a technical step.** You need a Google Cloud OAuth client or service account and either an extension file, a config file or a terminal command.
- **Third-party code holds your access.** Read the server's code or README before you authorize it, and revoke access when you stop using it.

I use the same pattern in client work. For a nonprofit digital agency, I built reporting automations that turn GA4 and Search Console data into ready-to-send client deliverables ([case study](/work/agency-ai-tools/)).

## How I help

I set up Claude skills and MCP servers that give AI controlled access to your systems, usually read-only to start. That work sits under my [AI automation](/services/ai-automation/) service. For an agency, I built plugins, browser extensions, Claude skills and reporting automations that package SEO and AEO processes into one-click workflows ([agency AI tools case study](/work/agency-ai-tools/)).

If you want Search Console, GA4 or your CRM connected to Claude with sensible permissions, [tell me about your setup](/contact/). If you are deciding between a fixed workflow and an agent, my guide to [AI agents vs AI workflows](/blog/ai-agent-vs-ai-workflow/) helps.

## FAQ

### How do I connect Google Search Console to Claude?

Create a Desktop app OAuth client in Google Cloud with the Search Console API turned on, install an MCP server such as mcp-gsc in Claude Desktop or Claude Code, then ask Claude to list your Search Console properties.

### What is MCP in SEO?

MCP in SEO means connecting an AI assistant such as Claude to SEO data sources, like Google Search Console, through an MCP server. You can then ask questions about your search data in plain English.

### Can I connect Search Console to Claude Code?

Yes. Add the server with the claude mcp add command, pass the path to your OAuth client file as an environment variable, then run /mcp inside Claude Code to check that it connected.

### Does a local Search Console MCP server work on claude.ai in the browser?

No. The mcp-gsc README says the local server runs on your machine and works in the Claude Desktop app, not in the claude.ai browser interface.

### Is a Search Console MCP server safe?

It can be, with read-only access. Google offers a read-only API scope, and mcp-gsc is read-only by default. Review any third-party server's code before you authorize it.

### Can Claude see AI Overviews data from Search Console?

Partly. Search Console now reports AI Overviews and AI Mode clicks and impressions by page, country, device and date, without queries or positions. Version 0.6.0 of mcp-gsc can pull that data.

### How many rows can Claude pull from Search Console?

The Search Console API returns up to 25,000 rows per request and only the top rows, not every row. Large sites may see different long-tail totals than the UI.

## Start with one question

Connect Claude to Search Console read-only, ask one specific question you answer every week, and check the result against the UI. If it saves you time, add the next question. If you want help setting it up, [get in touch](/contact/).

## Sources

- [What is the Model Context Protocol (MCP)?](https://modelcontextprotocol.io/introduction), Model Context Protocol docs
- [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol), Anthropic, November 25, 2024
- [mcp-gsc README](https://raw.githubusercontent.com/aminforou/mcp-gsc/HEAD/README.md), Amin Foroutan, GitHub, version 0.6.0
- [mcp-search-console](https://pypi.org/project/mcp-search-console/), PyPI, version 0.6.0, December 9, 2026
- [MCP in Claude Code](https://code.claude.com/docs/en/mcp), Claude Code docs
- [Authorize requests](https://developers.google.com/webmaster-tools/v1/how-tos/authorizing), Google Search Console API
- [Usage limits](https://developers.google.com/webmaster-tools/limits), Google Search Console API, updated August 28, 2025
- [Search Analytics: query](https://developers.google.com/webmaster-tools/v1/searchanalytics/query), Google Search Console API
- [Generative AI performance report](https://support.google.com/webmasters/answer/16984139), Search Console Help
- [AI features and your website](https://developers.google.com/search/docs/appearance/ai-features), Google Search Central, updated December 2, 2026
