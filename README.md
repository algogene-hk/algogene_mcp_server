# ALGOGENE MCP Server

<p align="center">
  <img src="assets/logo.png" alt="ALGOGENE logo" width="120" />
</p>

[![PyPI](https://img.shields.io/pypi/v/algogene-mcp-server)](https://pypi.org/project/algogene-mcp-server/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://pypi.org/project/algogene-mcp-server/)

Python MCP (Model Context Protocol) server for **ALGOGENE** — a quant/algo trading cloud platform.
Give any MCP client (Claude Desktop, Cursor, Cline, Gemini CLI, Claude Code, …) 40+ tools for
market data, backtesting, portfolio analytics, and broker-connected trading.

> Credentials stay non-custodial: the API key only accesses your own ALGOGENE account; real funds
> sit at your own broker. Backtests run on ALGOGENE cloud (20+ years of tick data, event-driven).

## Install

Requires Python 3.11+.

```bash
pip install algogene-mcp-server
```

Or zero-install with [uv](https://docs.astral.sh/uv/):

```bash
uvx algogene-mcp-server
```

## Configure

```bash
export ALGOGENE_USER=your_user_id       # Windows: setx ALGOGENE_USER your_user_id
export ALGOGENE_API_KEY=your_api_key
```

Get both from your ALGOGENE account (algogene.com → user settings → API key).

## Connect a client

Claude Desktop / Cursor / Cline (`mcp.json` / `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "algogene": {
      "command": "uvx",
      "args": ["algogene-mcp-server"]
    }
  }
}
```

No uv? Use `"command": "python", "args": ["-m", "algogene_mcp_server.main"]`.

Gemini CLI: this repo ships `gemini-extension.json` — install with
`gemini extensions install https://github.com/algogene-hk/algogene_mcp_server` (or clone + `gemini extensions link`).

## Tools (8 groups, 40+)

| Group | Tools |
|-------|-------|
| Instruments & econ series | get_instruments, get_instrument_meta, search_instrument, list_econs_series, search_econs_series, get_econs_series_meta |
| Real-time | get_realtime_prices, get_realtime_price_24hrchange, get_realtime_exchange_rate, get_realtime_news, get_realtime_weather, get_realtime_econs_calendar, get_realtime_econs_stat |
| Historical | get_history_price, get_history_news, get_history_weather, get_history_corp_announcement, get_history_econs_calendar, get_history_econs_stat, strategy_market_perf |
| Account status | get_session, list_accounts, get_positions, get_balance, get_opened_trades, get_pending_trades, set_account_config |
| Account history | strategy_trade, strategy_bal, strategy_pos, strategy_pl, strategy_cashflow, strategy_stats, strategy_logs |
| Orders | open_order, query_order, update_pending_order, update_opened_order, cancel_orders, close_orders |
| Strategy development | backtest_run, backtest_cancel, get_task_status |
| Marketplace apps | app_predict_sentiment, app_asset_allocation, app_portfolio_optimizer(+_custom), app_fourier_prediction, app_market_classifer, app_us_company_filing_hitory, app_algo_generator, app_performance_calculator |

Full parameter docs: algogene.com/community/post/382

## Example: backtest from your agent

1. `backtest_run` — submit a Python strategy script to ALGOGENE cloud
2. `get_task_status` — poll until done
3. `strategy_stats` / `strategy_pl` — read performance, drawdown, settings

## Transports

- `stdio` (default) — for local MCP clients
- `algogene-mcp-server --transport streamable-http --port 8080` — HTTP for testing/remote hosting

## Security notes

- API key is read from environment variables only; never hardcode it.
- Order tools execute on your connected broker accounts — review each order action in your client.
- MIT licensed. Support: support@algogene.com

## Links

- Platform docs: algogene.com/TechDoc · REST docs: algogene.com/RestDoc
- Tool reference post: algogene.com/community/post/382
- 3-min demo: youtube.com/watch?v=M_mrO8EPrdY
