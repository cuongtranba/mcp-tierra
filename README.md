# @cuongtran001/mcp-tierra

An MCP server for [tierra.vn](https://www.tierra.vn/) (Tierra Diamond jewelry, and its gold-price board), built with [mcp-anything](https://github.com/cuongtranba/mcp-anything). It drives a local browser through [agent-browser](https://github.com/vercel-labs/agent-browser). Every tool is a read and none needs an account.

> ⚠️ Automating a website may break its terms of service. This is a personal, local tool: it acts at human speed (one call every 3–5 s, at most 120 an hour) and stops at the first security challenge.

## Requirements

- [Bun](https://bun.sh) ≥ 1.4
- [agent-browser](https://github.com/vercel-labs/agent-browser) ≥ 0.37 (`npm i -g agent-browser && agent-browser install`)

## Install

Until this package is on npm, run it from GitHub with bun:

```sh
claude mcp add mcp-tierra -- bunx github:cuongtranba/mcp-tierra serve   # Claude Code; other clients: command "bunx", args ["github:cuongtranba/mcp-tierra", "serve"]
bunx github:cuongtranba/mcp-tierra eval                                 # prove the tools work on this machine
bunx github:cuongtranba/mcp-tierra doctor                               # check agent-browser, Chrome, the keychain and saved state
```

Once it is published as `@cuongtran001/mcp-tierra`, `bunx @cuongtran001/mcp-tierra install --client claude-code` (or `claude-desktop`, `cursor`, `print`) adds it for you. From a checkout, use `bun install` and then `bun bin/serve.ts <command>`.

To run it as an HTTP server that clients sign in to (OAuth; you approve each client with the code the server prints):

```sh
bunx github:cuongtranba/mcp-tierra serve --http --port 7341
claude mcp add --transport http mcp-tierra http://127.0.0.1:7341/mcp
```

## Tools

| Tool | What it does |
| --- | --- |
| `tierra_search_products` | Search jewelry by keyword, 40 per page: name, sale and regular price (VND), image, and the `category` and `slug` for `get_product`. Vietnamese keywords work best ("nhẫn cưới", "bông tai"). |
| `tierra_get_product` | One product: SKU, price (the lowest variant), specs, option choices (metal colour, karat, side stones), every variant with price and stock, images. |
| `tierra_gold_prices` | Today's buy and sell prices for one dealer: `sjc`, `pnj`, `doji`, `btmc`, `btmh`, `phu-quy`, `mi-hong`. |
| `tierra_compare_gold_prices` | One kind of gold across dealers: `vang-mieng` (SJC bars), `nu-trang-9999`, `vang-18k`, `vang-14k`, `vang-10k`. |
| `tierra_gold_price_history` | Daily prices for one price code (from the two tools above, e.g. `sjc-mieng`) between two dates. |

All five are verified by `eval`. Search and product pages are read as server-rendered HTML in one request, with a UI fallback that opens the page. The gold tools use tierra.vn's own JSON API and have no UI fallback.

tierra.vn sits behind Cloudflare, which refuses a browser that announces itself as headless. mcp-anything ≥ 0.5.0 presents a normal Chrome user agent. If calls still fail with HTTP 403, open the site once in a window (from a checkout: `bun bin/serve.ts serve --builder`, then `builder_probe_start` with `headed: true`).

## Development

This repository is a site package: `manifest.json` describes the site and mcp-anything does the rest. See [AGENTS.md](AGENTS.md).

## License

Apache-2.0
