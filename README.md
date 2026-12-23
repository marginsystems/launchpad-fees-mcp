# Launchpad Fees MCP server

[![npm version](https://img.shields.io/npm/v/launchpad-fees-mcp.svg)](https://www.npmjs.com/package/launchpad-fees-mcp)
[![CI](https://github.com/marginsystems/launchpad-fees-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/marginsystems/launchpad-fees-mcp/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

An MCP server that compares token launchpads by what they charge: what it costs to create a token, the trading fee on the bonding curve, how much has to be raised to graduate, and what trading costs after that.

It covers Solana, BNB Chain, Base, Robinhood Chain and Tron, and reads the numbers from the chain every six hours.

Made by [Alpha Meme Radar](https://alphamemeradar.com). No account, no API key.

| | |
| --- | --- |
| Remote MCP server | `https://alphamemeradar.com/mcp` |
| The same tool as a web page | [alphamemeradar.com/tools/launchpad-fees](https://alphamemeradar.com/tools/launchpad-fees) |
| REST API | [alphamemeradar.com/v1](https://alphamemeradar.com/v1), [OpenAPI](https://alphamemeradar.com/v1/openapi.json) |
| Local stdio bridge | `npx -y launchpad-fees-mcp` |
| MCP Registry name | `io.github.marginsystems/launchpad-fees` |

If it helps you, a star on this repo helps other people find it.

## Ask your agent

> Compare the launch cost and the trading fees of pump.fun, Raydium LaunchLab and four.meme.

> If I launch on pump.fun and buy for 1 SOL in the same transaction, what do I pay and what share of the supply do I get?

> How far is this token from graduating? This is its address.

## Tools

| Tool | What it does |
| --- | --- |
| `compare_launchpads` | What each launchpad charges to create and trade a token, how much a token has to raise to graduate, and where its liquidity goes. |
| `quote_launch` | What a creator pays to launch a token and buy the first tokens in the same transaction, and the share of the supply that buys. |
| `curve_point` | Token price, market cap and tokens sold when a launch has raised a given amount. |
| `graduation_progress` | How far one token is from graduating, live from the chain. |

Every tool is read-only. The limit is 60 calls a minute per network address.

## What an answer looks like

On December 23, 2026, `quote_launch` answered for a first buy of 2.5 SOL on pump.fun:

> Launching on pump.fun with an opening buy of 2.5 SOL costs 2.5 SOL in all, before network fees. It buys 81,596,958 tokens, 8.16% of the supply, and moves the market cap from 27.96 to 32.75 SOL.

The full answer also holds the data behind it, the sources and the time it is from.

## Connect

### Claude Code

```bash
claude mcp add --transport http launchpad-fees https://alphamemeradar.com/mcp
```

### Claude and ChatGPT

Add a custom connector with this address and no sign-in:

```text
https://alphamemeradar.com/mcp
```

### Cursor and other `mcpServers` clients

```json
{
  "mcpServers": {
    "launchpad-fees": {
      "url": "https://alphamemeradar.com/mcp"
    }
  }
}
```

### VS Code

In `.vscode/mcp.json`:

```json
{
  "servers": {
    "launchpad-fees": {
      "type": "http",
      "url": "https://alphamemeradar.com/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/marginsystems/launchpad-fees-mcp
```

### Clients that only run local servers

The bridge in this repo passes messages between a local client and the hosted server. It needs Node.js 20 or newer and has no dependencies.

```bash
claude mcp add launchpad-fees -- npx -y launchpad-fees-mcp
```

```json
{
  "mcpServers": {
    "launchpad-fees": {
      "command": "npx",
      "args": ["-y", "launchpad-fees-mcp"]
    }
  }
}
```

`LAUNCHPAD_FEES_MCP_URL` or `--url` points it at another address.

## Use it without MCP

Every tool also answers over plain HTTP:

```bash
curl "https://alphamemeradar.com/v1/quote_launch?launchpad=pumpfun&firstBuy=1"
```

An answer has a `summary` in plain words, the `data` behind it, the `sources` and the time it is from (`asOf`).

## Where the answers come from

The numbers are read from the chain through public nodes, or from the launchpad's own documentation where the chain does not hold them. Every value names its source and its time.

## Good to know

- These are facts, not advice. Nothing here says whether a token is safe or worth buying.
- A quote is exact for the launchpad's curve. Someone who buys a moment later can pay more.

## Develop

```bash
npm test
node bin/launchpad-fees-mcp.mjs --help
```

## License

MIT
