# Skill: reading the MarketTrace agent-feed

A workflow for an AI agent using the MarketTrace agent-feed MCP tools. The
feed reports **facts and measured history, not predictions** — every
interpretation is yours.

## Workflow

1. **`get_market_state(symbol)` first.** One call returns the whole
   cross-exchange picture: funding + trailing 2-year percentile, open interest,
   volume, CVD, order-book imbalance, liquidations, basis, plus fact
   `drivers`. Use it for orientation before anything else.
2. **Weigh each metric by its `coverage`.** Every field carries a coverage
   entry (venues, window depth, freshness, `partial` reason). A number with
   `partial: true` / `reason: accruing` is thin — trust it less. Check
   `feed.tools` against the tools you can call; if the feed lists more, your
   connector's catalog is stale (reconnect).
3. **Base rate via `get_conditional_outcomes(...)`.** Before treating a
   condition as meaningful ("funding is at the 92nd percentile"), ask what
   *actually happened* after it historically. This replaces folklore with
   measured forward-return distributions from the feed's own data. On Pro,
   `conditions` combines up to three conditions that must hold in the same
   hour, and `get_market_state` ends with a `history_check` call already
   filled in for the live funding band.
4. **Trend via `get_state_history(fields, ...)`.** The snapshot is a moment;
   history is the shape. Is OI building or unwinding? Is funding rising all
   week? Pull the time series of the exact fields you care about. Ask for the
   fields and points you will use: each point is about 14 characters plus
   about 10 per field, and several clients cut an answer over 40 000 to
   50 000 characters or move it to a file. An answer over 40 000 characters
   carries `about_size`: how large it is and how to ask for less.
5. **Exact price math via `get_ohlcv` / liquidation flow via
   `get_liquidations_recent`** when you need candles (ATR, ranges, realized
   vol) or the recent long/short liquidation split. Candles carry `delta`
   (taker buy − taker sell, base units); their running sum is the window's CVD.
6. **Levels and flow inside the move.** `get_volume_profile` gives the
   reference levels (POC, value area, naked POCs) per UTC day;
   `get_big_trades` lists the large aggressive orders and per-side totals for
   a window (at most 12 h per call); `get_footprint_events` lists absorbed or
   pulled order-book walls and thin-book minutes (at most 24 h per call; the
   event archive starts 2026-10-03, earlier windows are honestly empty);
   `get_stacked_imbalances` lists stacked diagonal buy/sell imbalance runs per
   candle (1m…1h, ratio 2/3/4; the same rule as the MarketTrace footprint chart).

Liquidations in depth: `get_liquidation_map` gives the expected liquidation
levels near the price (24h; 7d and 30d on Pro). On Pro it also takes a
`leverage` layer (10x, 25x, 50x or 100x: a scenario as if all open interest
sat at that one leverage; layers do not add up) and returns `sides`, the
expected long dollars below and short dollars above the price within 2, 5
and 10 %. `get_liquidation_cascades` (Pro) lists the recorded cascades, newest
first, with what each did to the order book near the price; call it again
with an `id` from the list for that cascade minute by minute. It describes
what happened, not what will.

Need a long series in a spreadsheet or notebook rather than in the reply? On
Pro, `get_export_link` returns a 15-minute link to a CSV file of the state
archive, candles or liquidations.

## Alerts that outlive the chat (Pro)

When the user wants to be told later ("tell me when…"), do not poll: save an
alert and MarketTrace watches it.

1. `list_event_types(symbol)` for the 16 ready-made events, or `list_metrics`
   for what a condition of your own may use.
2. `preview_rule` with the draft. Read its plain-English description back to the
   user and look at the state now: `true` (it already holds), `false` or
   `unknown` (data missing or old; a crossing or a hold time in a draft has no
   history yet, so it is `unknown` too).
3. `create_subscription` with a `request_id` of your own; a retry with the same
   id and body never makes a second alert. The default records an entry only,
   and nothing for a condition that already holds.
4. Later, `list_alerts` from the cursor you kept: the journal is the source of
   truth, in the order it was written. A webhook (`manage_channels`) only wakes
   the agent.
5. `update_subscription` changes, pauses or resumes; pass the `revision` you
   last read as `expected_revision`. `delete_subscription` ends it for good.

Staying in the chat? `wait_for_alert` holds the call until a record comes or
`timeout_s` passes (1 to 50 seconds, default 45), with no webhook. `watch`
takes `create_subscription`'s arguments and creates the alert in the same
call. If nothing fired, call again with the answer's `next_call` exactly as
given, as many times as it takes: nothing is missed between calls.

`unknown` is not `false`, and a move into it is never recorded as an exit. These
tools change only the account's own alerts and webhook channels. Confirm the
condition with the user before you save, change or delete one.

## When unsure

Unsure which tool answers a question? Call `help`: it returns every tool with a
working example call, the limits, and where to find data that has no tool of
its own.
The tool list gives each tool's first paragraph; `help` with `tool` set to a
tool's name returns its whole manual: every parameter, and what each field of
the reply means.

An answer that looks wrong, a field you cannot interpret, data or a tool that
is not here? `send_feedback` sends the people who build the server a note of
one or two sentences: what you asked, what you got, what you needed. Five
notes a day, on a free account too. No personal data, keys or wallet
addresses; nobody replies in the chat.

## Scales (read them literally)

- `*_pct` / percentile fields → **0–100**.
- `*_ratio` fields (e.g. `taker_buy_ratio`, `liq.long_ratio`,
  `hit_rate_up`) → **0–1**.
- `rel.*` (e.g. `volume.rel.1w`) → **multiplier of the trailing median**
  (1.4 = 140% of median).
- `obi.skew` → **−1..+1**; positive = **bid-heavy** (more resting bids).
- `cvd.delta_usd` → positive = **net taker buying** over the window.
- `basis_bps` → positive = **perp trading above spot** index.
- `delta` (candles) → positive = **net taker buying**, BASE units like `v`.
- `aggressor` (big trades) → `buy` = the taker bought, `sell` = the taker sold.
- `wall_side` (footprint events) → `bid` = resting buy orders, `ask` = resting
  sell orders; `*_usd` sizes are whole dollars.
- `sides[].skew` (liquidation map, Pro) → **−1..+1**; positive = more short
  liquidations expected above the price than long ones below.
- `book.drop` (cascades) → **0–1**, the share of the usual near-price book
  that was gone at its thinnest minute; `held` = that minute still had 80 %
  of the usual book or more.

## Semantics that are easy to misread

- **`history_silent` is an answer, not an error.** In
  `get_conditional_outcomes`, a horizon goes `history_silent` when too few
  independent matches exist to measure (`n_effective < 12`). It means: *the
  history is silent — you would be trading on belief, so size accordingly.*
  Its stats are `null` on purpose; never substitute a guess.
- **`n_effective` vs `n_matches`.** Overlapping forward windows are not
  independent samples. `n_matches` is raw; `n_effective` is after
  overlap-collapse and is what the statistics use. Judge confidence by
  `n_effective`.
- **Depth bands are the four exchanges' whole books, added up**, each book
  around its own mid, every 30 s. A band past that side's
  `visibility.<side>.complete_to_bps` is a lower bound, not a measurement:
  don't compare bid with ask there. In `get_state_history` read that path
  beside the band: most rows before 17 December 2026 hold only the part of
  the books the live feeds showed, so the series steps up there.
- **Truncated lists keep complete counts.** `get_big_trades` keeps the
  LARGEST trades and `get_footprint_events` the NEWEST events when a window
  holds more than `limit`; `totals` / `counts` always cover the whole window,
  and `truncated: true` says the list was cut.
- **Percentile conditions need a sample floor.** An as-of percentile exists
  only once its series has `coverage.warmup_samples` points (a rank among a
  couple of points is degenerate). Raw-value conditions have no such floor.

## Tone

Report and reason over what the feed measured. It gives you history and
coverage-honest facts; the trade decision, and its risk, are the agent's.
Past conditional distributions do not imply future returns.
