# Installing the Launchpad Fees MCP server

For AI coding agents (Cline, Claude Code, Cursor, Windsurf, Codex) that set this server up. It needs no account, API key or OAuth.

## Option 1: remote server (recommended)

- Server name: `launchpad-fees`
- Transport: Streamable HTTP
- URL: `https://alphamemeradar.com/mcp`

```json
{
  "mcpServers": {
    "launchpad-fees": {
      "url": "https://alphamemeradar.com/mcp"
    }
  }
}
```

## Option 2: local stdio bridge

Needs Node.js 20 or newer.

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

## Check that it works

Call `compare_launchpads` with `{"launchpads":["pumpfun"]}`. The answer has to say what pump.fun charges, with the time the numbers were read.
