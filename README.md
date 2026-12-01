# ThriveStack MCP Server

Connect Claude, Cursor, VS Code and other [Model Context Protocol](https://modelcontextprotocol.io) clients to your [ThriveStack](https://www.thrivestack.ai) **AI Visibility** data: how AI search engines mention and cite your brand, how you compare with competitors, and what to publish next.

**Server URL:** `https://api.app.thrivestack.ai/mcp`

## Quick start

Claude Code:

```bash
claude mcp add --transport http --scope user Thrivestack "https://api.app.thrivestack.ai/mcp"
```

Then start `claude`, run `/mcp`, select Thrivestack and sign in. Setup for Claude, ChatGPT, Cursor, VS Code, Windsurf and Gemini CLI is in the [setup guide](https://docs.thrivestack.ai/mcp/setup.html).

## Requirements

A ThriveStack account with AI Visibility. The server and the plugin are free to install and connect; what you see is the AI Visibility data of your own ThriveStack account, and your account's plan decides what is available.

## Authentication

Sign in with your ThriveStack account (OAuth 2.1) and approve the connection on the consent screen. Access is limited to the brands in your own ThriveStack account. Clients without OAuth support can use a Personal Access Token instead.

## Tools

69 tools in 16 groups. Most tools take the domain of one of your brands. The [Tools reference](https://docs.thrivestack.ai/mcp/tools.html) has every argument and example prompts.

| Group | Tools |
|---|---|
| Brands & Account (4) | `get_accessible_brands`, `get_brand_information`, `get_ai_visibility_setup_status`, `get_brand_kit` |
| Visibility & Citations (8) | `get_domain_report`, `get_prompt_metrics`, `get_domain_prompts`, `list_domain_topics`, `get_citation_probe_data`, `get_competitor_visibility`, `get_competitor_metrics`, `get_engine_visibility_trend` |
| Prompt Drilldown (6) | `get_domain_prompt`, `get_prompt_chats`, `get_prompt_chat`, `get_prompt_sources`, `get_prompt_top_brands`, `get_prompt_visibility_trend` |
| Probe Runs (3) | `get_probe_run`, `get_probe_result`, `get_probe_schedule` |
| Sources & Pages (6) | `get_url_report`, `get_cited_domains`, `get_source_mix_summary`, `get_source_trend`, `get_competitor_source_mix`, `get_source_run_days` |
| Site & Crawl Health (5) | `list_urls`, `get_url_details`, `get_url_funnel`, `get_search_console_status`, `get_technical_recommendations` |
| Traffic & Search Performance (5) | `get_page_traffic`, `get_search_performance`, `get_attribution_health`, `get_traffic_attribution_overview`, `get_traffic_attribution_sources` |
| AI Crawlers (4) | `get_agent_visit_addon`, `get_agent_visit_recommendations`, `get_ai_crawl_summary`, `get_ai_crawl_urls` |
| AI Revenue (3) | `get_ai_revenue_summary`, `get_ai_revenue_trend`, `get_ai_revenue_pages` |
| Content Audit (3) | `get_content_audit_summary`, `list_content_audit_pages`, `list_content_audit_sitemap_urls` |
| Prompt Research (2) | `list_prompt_research`, `get_prompt_research` |
| Recommendations (2) | `get_owned_content_recommendations`, `get_earned_content_recommendations` |
| Drafting & Saving (2) | `generate_content_outline`, `save_content_recommendations` |
| Managing Prompts & Probe Runs (9) | `track_prompts`, `archive_prompts`, `reactivate_prompts`, `reject_suggested_prompts`, `generate_suggested_prompts`, `suggest_more_topics`, `add_topics`, `start_probe_run`, `repair_probe_run` |
| ChatGPT Ads (6) | `get_chatgpt_ads_report`, `get_chatgpt_ads_prompt_scorecard`, `get_chatgpt_ads_prompt_detail`, `get_chatgpt_ads_rivals`, `get_chatgpt_ads_runs`, `get_chatgpt_ads_addon_status` |
| Diagnostics (1) | `check_connection` |

59 of the 69 tools are read-only. The other 10 change things in your brand: `save_content_recommendations`, which saves recommendations as suggested items for your team, and the nine tools under Managing Prompts & Probe Runs. Your AI client asks you to confirm before it runs them.

There is also one prompt, `ai_visibility_analyst`.

## ThriveStack Revenue Intelligence

Revenue, marketing and account analytics are a separate connector with its own address, `https://api.app.thrivestack.ai/revenue-intelligence/mcp`. See the [Revenue Intelligence docs](https://docs.thrivestack.ai/revenue/mcp/introduction.html).

## Documentation

The full documentation, including setup for each client, the complete tool reference and example prompts, lives on the ThriveStack docs site:

- [Introduction](https://docs.thrivestack.ai/mcp/introduction.html)
- [Setup guide](https://docs.thrivestack.ai/mcp/setup.html)
- [Tools reference](https://docs.thrivestack.ai/mcp/tools.html)
- [Prompts](https://docs.thrivestack.ai/mcp/prompts.html) and [use cases](https://docs.thrivestack.ai/mcp/use-cases.html)

## Support

Questions, problems or feedback: **support@thrivestack.ai**

[Terms of Use](https://www.thrivestack.ai/legal/terms-of-use) · [Privacy Policy](https://www.thrivestack.ai/legal/privacy)

## Plugins

This repository also publishes ThriveStack AI Visibility as a plugin, so you can install it in one step instead of configuring the server by hand.

| Marketplace | What it reads from this repository |
|---|---|
| **Cursor** | [`.cursor-plugin/marketplace.json`](.cursor-plugin/marketplace.json) and the plugin in [`plugins/thrivestack`](plugins/thrivestack) |
| **Claude** | The plugin folder [`plugins/thrivestack`](plugins/thrivestack) (`.claude-plugin/plugin.json` and `.mcp.json`) |

The plugin only points at the hosted server and adds one skill; it runs nothing on your computer. See [`plugins/thrivestack/README.md`](plugins/thrivestack/README.md).

## About this repository

```
plugins/thrivestack/     the plugin (Cursor and Claude manifests, MCP server reference, skill, logo)
.cursor-plugin/          Cursor marketplace manifest
server.json              the MCP Registry manifest
```

The docs site is the reference for tools and setup; the tool list above is a summary of it.

## License

MIT, see [LICENSE](LICENSE).
