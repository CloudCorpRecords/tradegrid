# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.gemalli/trade MCP server (v0.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `list_manufacturers`, `get_manufacturer`, `search_products`, `get_product`, `list_categories`, `lookup_hs_code`, `check_dual_use`, `partnership_inquiry`, `get_subscription_plans`, `get_buyer_search_offer`, `list_site_sections` — the kept captured surface, 11 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `tradegrid error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
