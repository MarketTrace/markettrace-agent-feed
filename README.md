# MarketTrace agent-feed

**Crypto perps microstructure for AI agents** — normalized
cross-exchange market state with self-declared coverage and freshness on
every metric, and alerts on it that keep watching after the chat closes.
Facts and normalization, no verdicts: the agent interprets.

- **Hosted MCP**: `https://api.markettrace.ai/mcp` (Streamable HTTP, OAuth — no API keys)
- **Official registry**: [`ai.markettrace/agent-feed`](https://registry.modelcontextprotocol.io/v0/servers?search=ai.markettrace)
- **Docs**: https://markettrace.ai/agents

This repo is the **front door** — connection configs, the interface contract,
and a thin stdio bridge. The data pipeline itself (4-venue ingest, archives,
normalization) is not open source.

---

## What it serves

9 assets (BTC, ETH, SOL, BNB, XRP, DOGE, HYPE, ZEC, ENA) across **Binance, Bybit, OKX,
Hyperliquid**:

| Tool | What it answers |
|---|---|
| `get_market_state` | One normalized snapshot: funding + its trailing 2-year percentile, OI, volume, CVD, order-book imbalance, liquidations, basis, drivers. *"Is ETH positioning stretched?"* |
| `get_funding_percentile` | Current funding ranked against its own trailing 2-year window (0–100) + same-sign streak. |
| `get_liquidations_recent` | Cross-exchange liquidation notional estimates for a window: USD, long/short split. |
| `get_ohlcv` | Consolidated cross-exchange candles (5m…1d) with per-candle delta (taker buy − taker sell), for ATR, ranges, CVD and RV math. |
| `get_conditional_outcomes` | Measured forward-return history after a stated condition — base rates instead of folklore. *"What happened historically after funding above the 90th percentile?"* |
| `get_state_history` | Time series of any numeric state field from the 15-minute archive — the trend view behind the snapshot. An answer over 40 000 characters says so in `about_size`, with how to ask for less. |
| `get_volume_profile` | Volume-profile levels per UTC day from the consolidated tape: POC, value area high/low, value-area width and its rank, a multi-day composite and naked POCs. *"Is price inside yesterday's value area?"* |
| `get_big_trades` | Large aggressive orders (fills sharing venue, side and timestamp summed into one trade): per-side totals plus the biggest prints with venue, price and USD size. *"Were the whale market orders buying or selling?"* |
| `get_footprint_events` | Order-book wall events from the 1-minute footprint: absorbed and pulled walls with peak, executed and closing size in USD, plus thin-book minutes. *"Were bid walls pulled before this drop?"* |
| `get_stacked_imbalances` | Stacked footprint imbalances from the consolidated tape: diagonal buy and sell runs per candle (1m…1h) with price band and USD size. *"Where did aggressive buyers stack up on BTC this morning?"* |
| `get_open_interest` | Cross-venue open interest, every contract counted once, with its 1h change in coins, the per-venue split and its 15-minute history. |
| `get_cvd` | Cumulative volume delta per candle with its running sum and approximate USD, from the same tape as `get_ohlcv`. |
| `get_liquidation_map` | Expected liquidation levels near the price with what was realized at each: 24h free; 7d and 30d, the leverage layers (10x, 25x, 50x, 100x) and the expected long and short sides with Pro. |
| `get_liquidations_history` | Long and short liquidations per time bucket over up to 31 days of the liquidation archive (Pro). |
| `get_liquidation_cascades` | Recorded liquidation cascades and what each did to the order book near the price: how far it fell, whether it held, minutes to recover; one cascade minute by minute by its id (Pro). *"How deep did the last BTC cascade take the book?"* |
| `get_export_link` | A link, valid for 15 minutes, to a CSV file of MarketTrace's own archives: the 15-minute market state, consolidated candles or individual liquidations (Pro). |
| `help` | A guide to the server itself: every tool grouped by the question it answers, a working example call for each, the symbols, how to read the scales, the limits, and where to find data that has no tool of its own. With `tool` (a tool's name): that tool's whole manual, meaning the full description, every parameter and what each field of the reply means; the tool list carries each tool's first paragraph. *"Which tool gives me open interest?"* |
| `send_feedback` | A note from the agent to the people who build the server: an answer that looks wrong, a field it could not interpret, data or a tool it needed and did not find. One or two sentences; 5 notes a day, on a free account too. |

### Alerts (Pro)

MarketTrace keeps watching a standing alert after the chat closes. The agent writes the
condition once; every enter or exit goes to the account's private journal and, if a channel
is connected, to a signed webhook. An agent that stays in the chat can wait for the alert
there with `wait_for_alert`.

| Tool | What it does |
|---|---|
| `list_event_types` | The 16 ready-made alert events, with whether each holds now for a coin. |
| `list_metrics` | The metrics, venues and price kinds a condition of your own may use. |
| `preview_rule` | Checks a draft alert without saving it: the rule in plain words and its state now per coin. |
| `evaluate_rule` | Evaluates a saved or draft rule once, now, with every operand's value. |
| `create_subscription` | A standing alert for 1 to 9 coins, on your own condition or a ready-made event. *"Tell me when BTC or ETH is down 2% in an hour and long liquidations pass $10 million."* |
| `list_subscriptions` | Your alerts with their status and their state per coin. |
| `update_subscription` | Changes, pauses or resumes an alert. |
| `delete_subscription` | Ends an alert; its journal stays readable. |
| `list_alerts` | The journal of enter and exit records, resumed from a cursor, or the delivery history. *"What fired since I last looked?"* |
| `get_alert` | One journal record, or one delivery with every attempt. |
| `manage_channels` | Connects, lists or removes signed webhook channels. |
| `wait_for_alert` | Waits inside the chat for an alert to fire, with no webhook: the call is held for up to 50 seconds, and the agent repeats it with the answer's `next_call` until a record comes. `watch` creates the alert in the same call. *"Stay here and tell me the moment BTC is down 2% in an hour."* |

A condition is one check or a group of up to 8 (`all` / `any`, nested), each on a metric of the
feed, for one venue or the aggregate, with an optional hold time. Missing or old data reads
`unknown`, not false: a gap alone never fires an alert and never ends one. The limits are 50
alerts and 3 webhook channels per account. Alerts describe what happened; they are not
trading signals.

**Data:** funding rates, open interest, cumulative volume delta (CVD), order-book depth, liquidations and liquidation cascades, OHLCV candles with per-candle delta, volume-profile levels, large aggressive orders, order-book wall events, stacked footprint imbalances.

**Honesty model:** every metric carries a `coverage` entry (venues, window
depth, freshness); thin history answers with disclosed depth instead of
made-up numbers; conditional outcomes go `history_silent` below the evidence
floor; every response self-declares its age. Reports history, not predictions.

**Free and Pro:** sign-in is free with an email, and 15 of the 30 tools work on a free
account. [MarketTrace Pro](https://markettrace.ai/pro) adds three data tools
(`get_liquidations_history`, `get_liquidation_cascades`, `get_export_link`), the twelve
alert tools, the 7- and 30-day liquidation map with its leverage layers and expected
sides, the whole state archive (free: the last 31 days), up to three conditions at once
in `get_conditional_outcomes`, a ready history check in `get_market_state`, and ten times
the rate limits. A free account that asks for a Pro feature gets the free part where
there is one (the 24-hour map, the last 31 days of the archive) with a `pro` field, and a
refusal otherwise; both name the price and carry an upgrade link tied to that account,
for the assistant to pass on.

## Connect

**Claude (web/desktop):** Settings → Connectors → *Add custom connector* →
`https://api.markettrace.ai/mcp` → authorize (a 6-digit code by email).

Every client signs in the same way: it opens a browser, you type your
email, and we send a 6-digit code. Read it on any device and type it on
that page.

**Claude Code** (adding the server does not sign you in, so run both):

```bash
claude mcp add --transport http markettrace https://api.markettrace.ai/mcp
claude mcp login markettrace
```

**Codex:**

```bash
codex mcp add markettrace --url https://api.markettrace.ai/mcp
codex mcp login markettrace
```

**Cursor:** add this to `~/.cursor/mcp.json` (or use *Add to Cursor* on
https://markettrace.ai/agents) and sign in when Cursor asks:

```json
{
  "mcpServers": {
    "markettrace": { "url": "https://api.markettrace.ai/mcp" }
  }
}
```

**Stdio-only clients** (via the standard OAuth-capable bridge):

```bash
npx -y mcp-remote https://api.markettrace.ai/mcp
```

More client configs in [`examples/mcp-configs.md`](examples/mcp-configs.md).

## Local stdio bridge (this repo)

[`mcp_server.py`](mcp_server.py) is a zero-dependency stdio bridge: it starts
and answers introspection (`initialize`, `tools/list`) with no credentials —
the bundled [`tools.json`](tools.json) is a snapshot of the hosted server's
own contract. Tool **calls** are proxied to the hosted endpoint when
`MARKETTRACE_BEARER` is set; without it they return a pointer to the hosted
OAuth endpoint instead of data. It holds no methodology — just a client.

**Refresh the contract:** `tools.json` is a `{version, generated_at, tools}` snapshot of the live server's `tools/list` — regenerate it by capturing that response and stamping the current contract version (mirrors `feed.version` in `get_market_state`).

```bash
python3 mcp_server.py            # Python 3.9+, no dependencies
```

Or with Docker:

```bash
docker build -t markettrace-bridge . && docker run -i markettrace-bridge
```

## Things to ask

- *"What's the market state for BTC — is positioning stretched?"*
- *"What happened historically after funding above the 90th percentile?"*
- *"How did open interest build over the last 3 days?"*
- *"How much got liquidated on ETH in the last hour — longs or shorts?"*
- *"Where are the key volume levels on BTC — any untested POCs nearby?"*
- *"Did a large resting order get absorbed on SOL in the last hour?"*
- *"Watch my limit at 50,000: alert me when Bybit's mid is within 15 bps of it."* (Pro)
- *"Wait in this chat until ETH long liquidations pass $5 million in an hour, then tell me."* (Pro)

## Terms

Informational market data only — **not financial advice**.
[Privacy Policy](https://markettrace.ai/privacy) ·
[Terms of Service](https://markettrace.ai/terms) ·
Contact: support@markettrace.ai

The bridge in this repo is MIT-licensed ([LICENSE](LICENSE)); the hosted
service is governed by the Terms above.
