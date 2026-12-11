# tradegrid

Verified manufacturer and wholesale product catalogue with HS lookups, rebuilt. tradegrid is a local forwarding client for the hosted MCP service at gemalli.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_manufacturers`** — List verified manufacturers published on Gemalli.
- **`get_manufacturer`** — Fetch one manufacturer's full profile: company description, country, certifications, and the identifiers of the same profile in other languages. Required: `slug`.
- **`search_products`** — PARTIAL RESULTS: `count` is how many came back, `total` how many match in all.
- **`get_product`** — Fetch one product's trade terms: minimum order quantity, lead time, Incoterms, HS code, packaging, price range, photos and the supplier it belongs to. Required: `slug`.
- **`list_categories`** — List the product categories on Gemalli with their names in the requested language.
- **`lookup_hs_code`** — Find the Harmonised System (HS) customs code for a product, by description or by code prefix. Required: `query`.
- **`check_dual_use`** — Check whether an HS customs code falls under EU dual-use export controls (Regulation 2021/821 and equivalents), optionally for a specific destination country. Required: `hs_code`.
- **`partnership_inquiry`** — Return Gemalli's partnership and investment terms and the founder's direct contact.
- **`get_subscription_plans`** — Explain how to get Gemalli pricing.
- **`get_buyer_search_offer`** — Read the buyer-search package offer — what the person buys in the «find buyers» order window: plans with prices in USD, company quotas, country limits, top-up rules, roles, the order stages and — for an HS code — the clarifying question and the buyer segments that fit each answer.
- **`list_site_sections`** — List the pages of gemalli.com you can direct this person to, with the label in their language and the address.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/tradegrid mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "tradegrid": {
      "command": "npx",
      "args": ["-y", "@reneturcios/tradegrid", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/tradegrid
docker run --rm ghcr.io/cloudcorprecords/tradegrid list_manufacturers '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
tradegrid list_manufacturers '{}'
tradegrid get_manufacturer '{"slug":"example-slug"}'
tradegrid --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `TRADEGRID_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://gemalli.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so tradegrid sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `tradegrid error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 11 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
