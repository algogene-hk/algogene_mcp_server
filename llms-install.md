# llms-install.md — instructions for LLM agents (Cline / agent-marketplace convention)

# ALGOGENE MCP Server — agent installation guide

ALGOGENE is a quant/algo trading cloud. This MCP server exposes 40+ tools: real-time and
historical market/economic data, strategy backtesting on 20+ years of tick data, portfolio
optimization, sentiment/prediction apps, and order execution on 30+ brokers.

## Requirements

- Python 3.11+
- ALGOGENE account: user ID + API key from https://algogene.com (user settings)

## Install (local, stdio)

```bash
pip install algogene-mcp-server
```

Or with uv (no install step):

```bash
uvx algogene-mcp-server
```

## Client configuration

Add to the MCP client config (Claude Desktop: claude_desktop_config.json; Cursor: mcp.json;
Cline: MCP servers settings):

```json
{
  "mcpServers": {
    "algogene": {
      "command": "uvx",
      "args": ["algogene-mcp-server"],
      "env": {
        "ALGOGENE_USER": "<user_id>",
        "ALGOGENE_API_KEY": "<api_key>"
      }
    }
  }
}
```

Fallback without uv:

```json
{
  "mcpServers": {
    "algogene": {
      "command": "python",
      "args": ["-m", "algogene_mcp_server.main"],
      "env": {
        "ALGOGENE_USER": "<user_id>",
        "ALGOGENE_API_KEY": "<api_key>"
      }
    }
  }
}
```

## Verify

Ask the agent: "list my ALGOGENE accounts" → it should call `list_accounts`.

## Safety

Order tools (open_order, cancel_orders, close_orders) execute on the user's connected broker
accounts — always confirm instrument, side, and size with the user before invoking.

## Docs

- Platform: https://algogene.com/TechDoc
- REST API: https://algogene.com/RestDoc
- Full tool reference: https://algogene.com/community/post/382
