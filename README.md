<p align="center">
  <a href="https://tapetide.com/mcp">
    <img src="https://assets.tapetide.com/logo-filled-tight.svg" alt="Tapetide — Indian Stock Market MCP Server for Python" width="80" />
  </a>
</p>

<h1 align="center">Indian Stock Market MCP Server for Python — NSE & BSE Data via uvx</h1>

<p align="center">
  <strong>The official Python package of the Tapetide Indian stock market MCP server: 65 tools (72 including aliases) to search, screen and analyze about 8,000 NSE and BSE stocks from Claude, ChatGPT, Cursor, VS Code, Codex, Gemini CLI and any MCP client. Install with <code>uvx</code> or <code>pip</code>.</strong>
</p>

<p align="center">
  <a href="https://pypi.org/project/tapetide-mcp/"><img src="https://img.shields.io/pypi/v/tapetide-mcp" alt="PyPI version" /></a>
  <a href="https://pypi.org/project/tapetide-mcp/"><img src="https://img.shields.io/pypi/pyversions/tapetide-mcp" alt="Python versions" /></a>
  <a href="https://www.npmjs.com/package/tapetide-mcp"><img src="https://img.shields.io/npm/v/tapetide-mcp?label=npm" alt="npm version" /></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.tapetide/stock-research-mcp"><img src="https://img.shields.io/badge/MCP%20Registry-com.tapetide%2Fstock--research--mcp-blue" alt="Official MCP Registry" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="https://tapetide.com/mcp">Documentation</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#works-with">Client Setup Guides</a> •
  <a href="#tools">65 Tools</a> •
  <a href="#example-prompts">Example Prompts</a> •
  <a href="#common-questions">Questions</a> •
  <a href="https://pypi.org/project/tapetide-mcp/">PyPI</a> •
  <a href="https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp">Node.js version</a>
</p>

<!-- mcp-name: com.tapetide/stock-research-mcp -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp/main/docs/images/hero-dark.svg">
    <img src="https://raw.githubusercontent.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp/main/docs/images/hero-light.svg" alt="An AI assistant screens NSE and BSE stocks and lists six matches" width="100%">
  </picture>
</p>

`tapetide-mcp` is an **Indian stock market MCP server** for Python that gives AI assistants live, structured data on every **NSE** and **BSE** listed company, from Nifty 50 and Sensex heavyweights to SME stocks. Connect it to **Claude**, **ChatGPT**, **Cursor**, **VS Code**, **Codex** or **Gemini CLI** and ask in plain English for share prices, quarterly financials, a 346-ratio stock screener, technical indicators, FII/DII flows, option chains and IV, corporate filings, IPOs, bulk deals and your portfolio P&L.

This is the Python distribution, for setups that already run Python or `uv` and would rather not install Node.js. It is functionally identical to the [npm package](https://www.npmjs.com/package/tapetide-mcp) ([source](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp)) and has **zero runtime dependencies** — standard library only.

**One-line install** (Claude Code, with a free token from [tapetide.com/settings/tokens](https://tapetide.com/settings/tokens)):

```bash
claude mcp add tapetide -e TAPETIDE_TOKEN=your_token_here -- uvx tapetide-mcp
```

**65 tools** (72 including aliases) · **about 8,000 NSE/BSE stocks** · **Python 3.10+, zero dependencies** · **Free for your first 7 days: 100 tool calls a day** · [Setup guides for 16 clients](https://tapetide.com/mcp)

## What you can ask

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp/main/docs/images/tools-dark.svg">
    <img src="https://raw.githubusercontent.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp/main/docs/images/tools-light.svg" alt="The 65 tools by topic" width="100%">
  </picture>
</p>

**Want to test a trading strategy?** Use the [Strategy Backtesting MCP](https://github.com/Tapetide-hq/indian-stock-market-strategy-backtesting-mcp): options, futures and stocks on past NSE and BSE prices, with fees and every trade. Install it with `uvx indian-stock-market-backtesting-mcp`, or see [tapetide.com/backtest](https://tapetide.com/backtest). It needs a paid plan.

## Works with

Step-by-step setup guides for every major MCP client:

| Chat apps | Code editors & IDEs | Terminal agents |
|---|---|---|
| [Claude.ai](https://tapetide.com/mcp/claude-ai) | [Cursor](https://tapetide.com/mcp/cursor) | [Claude Code](https://tapetide.com/mcp/claude-code) |
| [ChatGPT](https://tapetide.com/mcp/chatgpt) | [VS Code (GitHub Copilot)](https://tapetide.com/mcp/vscode) | [Codex CLI](https://tapetide.com/mcp/codex) |
| [Claude Desktop](https://tapetide.com/mcp/claude-desktop) | [Windsurf](https://tapetide.com/mcp/windsurf) | [Gemini CLI](https://tapetide.com/mcp/gemini-cli) |
| [Grok](https://tapetide.com/mcp/grok) | [Kiro](https://tapetide.com/mcp/kiro) | [OpenCode](https://tapetide.com/mcp/opencode) |
| | [Zed](https://tapetide.com/mcp/zed) | [Command Code](https://tapetide.com/mcp/commandcode) |
| | [Cline](https://tapetide.com/mcp/cline) | |
| | [Antigravity](https://tapetide.com/mcp/antigravity) | |

Any other client that speaks the Model Context Protocol works too, over remote HTTP or local stdio.

## Quick Start

1. Get a free token at [tapetide.com/settings/tokens](https://tapetide.com/settings/tokens)
2. Add the server to your MCP client.

### With uvx (recommended — no install step)

```json
{
  "mcpServers": {
    "tapetide": {
      "command": "uvx",
      "args": ["tapetide-mcp"],
      "env": {
        "TAPETIDE_TOKEN": "your_token_here"
      }
    }
  }
}
```

[Install uv](https://docs.astral.sh/uv/getting-started/installation/) if you don't have it: `curl -LsSf https://astral.sh/uv/install.sh | sh`

### With pip

```bash
pip install tapetide-mcp
```

```json
{
  "mcpServers": {
    "tapetide": {
      "command": "tapetide-mcp",
      "env": {
        "TAPETIDE_TOKEN": "your_token_here"
      }
    }
  }
}
```

`python -m tapetide_mcp` works too, if the console script isn't on your client's `PATH`.

### Claude Code

```bash
claude mcp add tapetide -e TAPETIDE_TOKEN=your_token_here -- uvx tapetide-mcp
```

### Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.tapetide]
command = "uvx"
args = ["tapetide-mcp"]
env = { TAPETIDE_TOKEN = "your_token_here" }
```

### No local install at all

Chat apps (claude.ai, chatgpt.com, Grok, Gemini) can connect straight to the remote server — add `https://mcp.tapetide.com/mcp` as a custom connector and sign in with Google.

> **Python 3.10+** required for the local option.

## How It Works

```
┌─────────────────┐   stdio (JSON-RPC)   ┌──────────────────┐     HTTPS      ┌─────────────────────┐
│  AI Assistant   │ ◄──────────────────► │  tapetide-mcp    │ ◄────────────► │  mcp.tapetide.com   │
│  (Claude, etc.) │                      │  (this package)  │                │  (remote server)    │
└─────────────────┘                      └──────────────────┘                └─────────────────────┘
```

The package is a lightweight stdio bridge. It:

- Reads JSON-RPC from stdin, forwards it to the remote Tapetide MCP server, writes responses to stdout
- Auto-detects framing: newline-delimited JSON or Content-Length framed
- Exchanges your refresh token for a 1-hour access token and refreshes it before expiry
- Unwraps SSE responses from the remote server
- Identifies your MCP client to the remote via `User-Agent`, echoes the negotiated protocol version, and replays the `Mcp-Session-Id`
- Warns on stderr when the server rate-limits a call

All tools run on the remote server. Because the bridge forwards JSON-RPC verbatim, new tools are available the moment they ship — no package upgrade needed.

## Authentication

| Method | How it works | Best for |
|--------|-------------|----------|
| **Google OAuth** | Browser sign-in, automatic token refresh | AI chat apps (Claude.ai, ChatGPT, Grok, Gemini) |
| **Personal Token (remote)** | `Authorization: Bearer tpt_rt_...` header | Clients with URL-based MCP (VS Code, Kiro, Zed) |
| **Personal Token (local)** | `TAPETIDE_TOKEN` env var via uvx/pip | stdio MCP clients (Cursor, Windsurf, Claude Desktop, Codex) |

## Tools

> Tip: ask your assistant to call `read_me` first. It returns the full in-session guide — every
> tool by category, usage patterns, and the rules the server expects clients to follow.
>
> Three tools carry an interactive view for hosts that support [MCP Apps](https://github.com/modelcontextprotocol/ext-apps)
> (Claude, Claude Desktop, VS Code Copilot): `get_price_history` renders the price and volume chart,
> `market_heatmap` the index treemap, and `screen_stocks` the sortable results table. Text-only hosts
> get the same JSON result with nothing missing.

<!-- tools:start — mirrors the server's tool catalog. Checked against the live server's tools/list by
     scripts/check-catalog-parity.mjs (CI: .github/workflows/ci.yml). When the catalog changes,
     regenerate this block; do not hand-edit an individual count. -->

### 🔍 Discovery & Screening (5 tools)

| Tool | Description |
|------|-------------|
| `search_stocks` | Resolve a company to its symbol by name, symbol, BSE code, or ISIN — including brand names and post-rename aliases (`Zomato` → `ETERNAL`). Filter by sector/industry. |
| `screen_stocks` | Fundamental screener over 346 ratios — PE, ROCE, sales growth, debt/equity, Piotroski score. Plain-English query syntax with AND/OR logic and cross-field comparisons. |
| `screen_stocks_technical` | Real-time technical screener — RSI, MACD, SMA/EMA crossovers, Bollinger Bands, ADX, volume, momentum. Supports `crosses_above`/`crosses_below`. |
| `get_screener_ratios` | Search or browse the full 346-ratio catalog to get exact ratio names for a query. |
| `get_trending_stocks` | Today's top gainers, losers, and most-active stocks from the Nifty 500. |

### 📊 Company Analysis (11 tools)

| Tool | Description |
|------|-------------|
| `get_company_profile` | Full overview — sector, business summary, pros/cons, fundamentals, growth metrics, current quote. Optionally add technicals (20+ indicators), analyst ratings, and peers in the same call. |
| `get_stock_quote` | Live price — LTP, change %, volume, market cap, PE, PB, 52-week high/low. |
| `get_batch_quotes` | Up to 20 stock quotes in a single call. |
| `get_price_history` | Daily or weekly OHLCV with delivery %. Up to 2,000 sessions per call, pageable further back. |
| `get_financials` | Quarterly + annual P&L, balance sheet, cash flow, and ratios. Each period is stamped with when it was actually published, so backtests can avoid look-ahead bias. |
| `get_batch_financials` | One statement section (quarterly results, P&L, balance sheet, cash flow, or ratios) for up to 10 companies in a single call, for side-by-side comparison. |
| `get_shareholding` | Promoter, FII, DII, and public holdings quarter by quarter. |
| `get_forecasts` | Analyst EPS, revenue, EBITDA, net income, ROA, and ROE estimates against actuals — for spotting earnings surprises. |
| `get_stock_events` | Sentiment-tagged news, corporate actions (dividends, splits, bonuses, AGMs), and filings (results, presentations, concall transcripts, annual reports). |
| `get_stock_ownership` | Dividend history with yields + which mutual fund schemes hold the stock and at what share of AUM. |
| `get_valuation_history` | P/E, P/B, and EV/EBITDA for each past day or month, with the results known at the time. |

### 🏛️ Market-Wide Data (15 tools)

| Tool | Description |
|------|-------------|
| `get_market_pulse` | The at-a-glance daily snapshot — FII/DII net flows, Nifty 50 valuations, and India VIX in one call. |
| `get_fii_dii_detail` | 30 days of daily cash-market flows, F&O participant long/short OI, weekly/monthly/yearly aggregates, buy/sell streaks, cumulative net flows. |
| `get_fii_dii_flows` | Alias of `get_fii_dii_detail`. |
| `get_fpi_sectors` | FPI investment by sector — AUM share, fortnightly change, 1-year cumulative flow. |
| `get_market_news` | Market-wide news across categories with sentiment and related symbols. |
| `get_market_data` | One dispatcher for seven daily feeds via `dataset`: `deals`, `fno_ban`, `deliveries`, `ipo`, `mtf`, `slbm`, `signals`. |
| `get_ipo` | One IPO in full, by name: timetable through refund, demat credit and listing, lots per category, reserved shares including anchor, the anchor book with lock-in dates, latest bids per category, the unofficial grey market premium, KPIs, financials, and peers. |
| `market_heatmap` | Every constituent of an index with market cap, PE, PB, returns from 1d to 5y, volume, sector — 36 indices. |
| `market_valuations` | Index PE, PB, and dividend yield over time. Up to 20 years. |
| `get_india_vix` | The India VIX fear gauge — latest level, daily change, recent history. |
| `get_results_declared` | Companies that filed quarterly results in a time window, newest first, with filing time, revenue, and net profit. Pass up to 500 symbols to check just your own list. |
| `get_lender_metrics` | Quarterly bank and NBFC metrics for one stock, each value with its filing date: gross and net NPA and capital ratios (banks), provisions, deposits, advances, borrowings, and a computed NIM. |
| `get_sector_metrics` | Sector figures as companies state them: CRAR, CASA, and NIM for banks, NPA and AUM for NBFCs, embedded value and solvency for insurers, presales for developers. |
| `get_index_performance` | Rank ~140 NSE indices by return over completed weeks or months. Filter to sectoral, broad, thematic, or strategy families — the right answer to "which sector led last month". |
| `get_index_history` | OHLC level series plus PE/PB/dividend yield for a single index. The index counterpart of `get_price_history`. |

### 💰 Mutual Funds (6 tools)

| Tool | Description |
|------|-------------|
| `get_mutual_fund` | A scheme by name, scheme code, or ISIN: category, plans, latest NAV, trailing and calendar-year returns, expense ratio and its changes, objective, benchmark, riskometer, exit load, minimums, and fund managers, plus volatility, Sharpe, and Sortino computed from its NAVs. |
| `get_mutual_fund_nav_history` | Daily NAV history of one plan, from as early as 1986. Long ranges come back as weekly, monthly, or quarterly period-end NAVs so they fit one page. |
| `get_mutual_fund_portfolio` | A fund's month-end portfolio, every line with value and weight, plus asset-class, industry, market-cap, and debt-maturity summaries. Also shows what a fund bought and sold since an earlier month, and which funds hold a given stock. |
| `get_mutual_fund_portfolio_turnover` | A fund's portfolio turnover ratio by month, for the whole portfolio and the equity part where given. |
| `get_debt_securities` | The bonds and money-market paper that funds hold, by ISIN: issuer, type, coupon, maturity, latest credit rating with agency and date, and how many funds hold each. |
| `screen_mutual_funds` | Rank and filter funds by category, fund house, benchmark, 1/3/5-year returns against the benchmark, expense ratio, and average AUM, or compare up to 10 schemes side by side. A single category adds its quartiles. |

### 🎲 Derivatives & Risk (5 tools)

| Tool | Description |
|------|-------------|
| `get_option_chain` | Per-strike index option chain with IV, full Greeks, bid/ask, open interest, max pain, PCR. NIFTY, BANKNIFTY, FINNIFTY, MIDCPNIFTY — a stamped end-of-day snapshot. |
| `get_option_iv_history` | Session-by-session ATM IV, IV rank, IV percentile, realised vol, PCR, max pain, 25-delta skew for ~556 underlyings, individual stocks included. |
| `get_options_analytics` | Latest per-expiry aggregates — ATM IV, IV rank/percentile, realised vol, PCR by OI and volume, max pain, skew, call/put OI. |
| `get_promoter_pledge` | Promoter share-pledge percentage by quarter plus pledge/release events — a standard governance red-flag check. |
| `get_credit_ratings` | Credit-rating actions by agency with rating, action, and outlook over time. |

### 🔬 Research & Scoring (4 tools)

| Tool | Description |
|------|-------------|
| `get_stock_deals` | Bulk, block, insider, and substantial-acquisition (SAST) disclosures per stock, with counterparty, side, quantity, value. |
| `get_tapetide_score` | The deterministic 0-100 Tapetide Score for one stock with its six pillar sub-scores, band, percentile, data confidence, and any governance caps or red flags. |
| `screen_tapetide_scores` | Rank and filter the scored universe by band, size bucket, sector, score window, and confidence, with cursor pagination. |
| `get_earnings_call_summary` | Structured digest of recent earnings-call transcripts and investor presentations — highlights, risks, guidance, headline metrics. |

### 📄 Filing Text (3 tools)

Parsed filings as text — read the annual report or transcript itself, not just a digest.

| Tool | Description |
|------|-------------|
| `list_company_documents` | Index of a company's parsed filings — concall transcripts, annual reports, investor presentations, IPO documents — with `doc_id`, period, page count, what is available for each, and links to the PDF and full Markdown. Call this first. |
| `get_document_summary` | Investor digest of one filing by `doc_id` (or the newest of a `doc_type`): summary, highlights, risks, management guidance, key metrics. Capped at 6k chars; `truncated: true` marks an abridged digest. |
| `read_document` | The Markdown text of a filing by `doc_id` and page range, with `<!-- page N -->` markers to cite from. At most 12 pages / 24k chars per call; the result names the pages returned and the `next_pages` to fetch. |

### ⏳ Point-in-Time & Backtest Safety (6 tools)

| Tool | Description |
|------|-------------|
| `get_adjustment_factors` | Split and bonus adjustment timeline for reconstructing raw prices — plus the rights and demerger events that carry no reliable factor at all. |
| `get_observation_status` | Per-calendar-day reason a price is present or missing: traded, weekend, holiday, pre-listing, delisted, or no print. A missing day is not a zero return. |
| `get_index_membership_asof` | Was a stock in an index on a given date? Answers `present`, `uncertain`, `absent`, or `out_of_coverage` — survivorship-bias-aware universe construction. |
| `get_stock_index_memberships` | Every tracked index a stock has been in, one row per membership spell with when it began and ended. An empty list means none since each index's record began, not never. |
| `resolve_identifier_asof` | Map a historical symbol or ISIN to the company that held it on a date, for old holdings files and recycled tickers. |
| `get_identifiers_asof` | The reverse lookup — which symbol and ISIN a company traded under at a point in time. |

### 💼 Portfolio (6 tools)

Requires a connected Tapetide account.

| Tool | Description |
|------|-------------|
| `get_user_portfolio` | Holdings with live prices, absolute and % P&L, invested value, weight, sector, market-cap class. |
| `add_portfolio_stocks` | Add holdings singly or in bulk, including rows parsed from a broker CSV or screenshot. Duplicates merge on a weighted-average price. |
| `update_portfolio_stock` | Update quantity and average price after a top-up or partial sell. |
| `remove_portfolio_stocks` | Remove holdings from the portfolio. |
| `save_portfolio` | Create a named portfolio, or rename one or make it the default. |
| `delete_portfolio` | Delete a whole portfolio with its holdings and import history, after you confirm. |

### 👁️ Watchlist (5 tools)

Requires a connected Tapetide account.

| Tool | Description |
|------|-------------|
| `get_watchlist` | Every followed stock with sector and industry. |
| `add_to_watchlist` | Follow one or many stocks. Idempotent. |
| `remove_from_watchlist` | Unfollow one or many stocks. |
| `save_watchlist` | Create a named watchlist, optionally with stocks, or rename one or make it the default. |
| `delete_watchlist` | Delete a whole watchlist with its stocks, after you confirm. |

### 📖 Guide & Aliases (6 tools)

| Tool | Description |
|------|-------------|
| `read_me` | The full in-session guide — every tool by category, the SEBI disclaimer rule, portfolio-first behaviour, parallel-call patterns. Assistants should call it first. |
| `scan_movers` | Alias of `get_trending_stocks`. |
| `get_live_quote` | Alias of `get_stock_quote`. |
| `get_stock_news` | Alias of `get_stock_events` with `type: "news"`. |
| `get_corporate_actions` | Alias of `get_stock_events` with `type: "corporate_actions"`. |
| `run_preset_screen` | Redirect that points a preset-screen request at the screener tool that can actually answer it. |

<!-- tools:end -->

### Retired tool names

These names were removed. Calling one returns a message naming its replacement, so a client can
recover in the same turn — but new integrations should use the replacement directly.

| Retired | Replacement |
|---------|-------------|
| `market_deals` | `get_market_data` with `dataset: "deals"` |
| `market_fno_ban` | `get_market_data` with `dataset: "fno_ban"` |
| `market_deliveries` | `get_market_data` with `dataset: "deliveries"` |
| `market_ipo` | `get_market_data` with `dataset: "ipo"` |
| `market_mtf` | `get_market_data` with `dataset: "mtf"` |
| `market_slbm` | `get_market_data` with `dataset: "slbm"` |
| `market_signals` | `get_market_data` with `dataset: "signals"` |
| `get_quant_signal` | `get_tapetide_score` (a different measurement, not a rename) |
| `screen_by_quant_signal` | `screen_tapetide_scores` (a different measurement, not a rename) |

## Example Prompts

### Stock Research

```
"Give me a complete analysis of Reliance Industries — financials, debt trend,
 analyst target price, and what mutual funds are holding it"

"Compare HDFC Bank and ICICI Bank — quarterly profit growth, ROE, shareholding
 changes, and analyst consensus"

"Pull the last 4 quarters of TCS financials — revenue growth, margin trend,
 and cash flow. How does it compare to Infosys?"
```

### Stock Screening

```
"Find mid-cap stocks where FII holding increased last quarter, ROE > 15%,
 and RSI below 40 — accumulation candidates"

"Screen for stocks with MACD bullish crossover, volume 2x average, and
 within 10% of 52-week high"

"Which small-caps have debt-to-equity below 0.5, operating margin above 20%,
 and PE below 15?"
```

### Institutional Flows

```
"FIIs have been selling for 5 days — show me daily numbers and which sectors
 they're pulling out of"

"Compare FII vs DII flows for the last month with Nifty 50 PE — are we near
 a historical bottom?"

"Show F&O participant-wise open interest — are FIIs net long or short in
 index futures?"
```

### Portfolio & Watchlist

```
"Add these to my portfolio: 10 RELIANCE at ₹1350, 50 TCS at ₹3800,
 25 HDFCBANK at ₹1650"

"I bought 10 more RELIANCE at ₹1400 — update my portfolio and show
 my new average cost"

"Which of my holdings are technically weak? Show RSI and MACD for each"

"Watch TATAMOTORS, MARUTI, M&M — compare their PE ratios and quarterly
 sales growth"
```

### Derivatives & Volatility

```
"Is RELIANCE implied volatility high right now? Show IV rank and percentile
 versus realised vol over the last year"

"Show the NIFTY option chain around ATM — open interest by strike, max pain,
 and the put-call ratio"

"Which sectors led the last 3 completed weeks? Rank the sectoral indices"
```

### Scoring & Risk Screens

```
"What's the Tapetide Score for TATASTEEL and why — break down the pillars"

"Show me Strong-band pharma stocks among large and mid caps"

"Any governance red flags on this stock? Check promoter pledge trend and
 recent credit rating actions"
```

### Backtest Safety

```
"Was IDEA in the Nifty 500 on 2019-03-31? I need point-in-time membership,
 not today's list"

"This stock shows a 60% single-day move in 2022 — was that a split or a real
 return? Check the adjustment factors"
```

### Daily Market Briefing

```
"Full market briefing — FII/DII flows, F&O ban stocks, bulk deals above
 50 crores, top delivery stocks, and breakout signals"

"Is the market overvalued? Show Nifty 50 PE vs 5-year and 10-year averages"

"Show the Nifty 50 heatmap — which sectors dragged the index today?"
```

## Data Coverage

| Category | What's included |
|----------|----------------|
| **Stocks** | About 8,000 NSE and BSE listed companies, including SME |
| **Price data** | Daily OHLCV up to 2,000 days + weekly aggregation + delivery % |
| **Financials** | Quarterly + annual P&L, balance sheet, cash flow, 50+ ratios |
| **Screener** | 346 fundamental ratios + real-time technical indicators + cross-field comparisons |
| **Technicals** | RSI, SMA, EMA, MACD, Bollinger Bands, ADX, ATR, Supertrend, Stochastic, CCI, pivot points, 8 candlestick patterns |
| **Institutional** | FII/DII daily cash flows, F&O participant OI, FPI sector-wise allocation, buy/sell streaks |
| **Market data** | Bulk/block deals, F&O ban, IPOs, delivery %, MTF, SLBM, heatmaps, signals |
| **Indices** | ~140 NSE indices — level history with PE/PB/DY, plus weekly/monthly return rankings by sector, broad, thematic, and strategy family |
| **Derivatives** | Index option chains with IV and full Greeks, OI, max pain, PCR; IV rank/percentile and realised-vol history for ~556 underlyings including single stocks; India VIX |
| **Analyst** | Buy/hold/sell consensus + EPS/revenue/EBITDA/ROE forecasts with actuals vs estimates |
| **Ownership** | Shareholding patterns (quarterly), dividend history, mutual fund scheme-level holdings |
| **Large trades** | Bulk, block, insider (designated-person), and SAST disclosures with counterparty and value |
| **Governance & risk** | Promoter share-pledge history and events, credit-rating actions by agency with outlook |
| **Scoring** | Tapetide Score — deterministic 0-100 rating with six pillar sub-scores, band, percentile, data confidence, governance caps |
| **Point-in-time** | Split/bonus adjustment factors, per-day observation status, as-of index membership, historical symbol/ISIN resolution — for survivorship-bias-aware backtests |
| **News & Events** | Sentiment-tagged news, corporate actions, filings (annual reports, concall transcripts), AI digests of earnings calls and investor presentations |
| **Filing text** | Concall transcripts, annual reports, investor presentations and IPO documents parsed to page-addressed Markdown, with per-document summaries and PDF/Markdown download links |
| **Portfolio** | Live P&L tracking, sector breakdown, broker CSV import (10+ Indian brokers) |

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `TAPETIDE_TOKEN` | Yes (local) | — | Personal API token from [tapetide.com/settings/tokens](https://tapetide.com/settings/tokens) |
| `TAPETIDE_MCP_URL` | No | `https://mcp.tapetide.com` | Override remote server URL |
| `TAPETIDE_DEBUG` | No | `0` | Set to `1` for debug logging to stderr |

## Rate Limits

Limits are per Tapetide account and identical across all three access methods (OAuth, remote token,
and this Python bridge) — they follow your plan, not your transport.

| Scope | Free plan | Paid plans |
|-------|-----------|------------|
| Per day | 100 tool calls, for the first 7 days after signup | Per your plan, see [tapetide.com/pricing](https://tapetide.com/pricing) |
| After the first 7 days | Tool calls need a paid plan | No time limit |
| Per calendar month | No monthly cap | Per your plan (custom on Enterprise) |
| Burst | 60 tool calls per minute | 60 tool calls per minute |

Only **successful tool calls** consume quota. Protocol traffic (`initialize`, `tools/list`) and
burst-denied calls are free. Daily and monthly windows reset on IST boundaries.

When a limit is hit, the server replies with a normal JSON-RPC result carrying `isError: true` and a
message naming the binding cap and its reset time, so your assistant relays it instead of retrying.
Responses carry `X-RateLimit-Reset`, and denials add `Retry-After`. The numeric quota itself is not
exposed as a header — check current usage at
[tapetide.com/settings/tokens](https://tapetide.com/settings/tokens).

## Common questions

### Is this the official NSE or BSE MCP server?

No. Tapetide is an independent company and is not part of NSE or BSE. It is an MCP server for company research on NSE and BSE stocks: financials, shareholding, a stock screener, FII/DII flows, options and filings. To choose between servers, see [MCP servers for the Indian stock market compared](https://tapetide.com/mcp/compare).

### How do I connect Indian stock market data to Claude?

Open the [Tapetide listing in Claude's directory](https://claude.ai/directory/connectors/tapetide), press Connect and sign in with Google. There is no package to install, no token to create and no code to write. For ChatGPT, follow the [ChatGPT setup guide](https://tapetide.com/mcp/chatgpt).

### Is it free?

You get 100 tool calls a day for the first 7 days after you sign up, with no card. After that, tool calls need a [paid plan](https://tapetide.com/pricing).

### Can it buy or sell shares?

No. No tool places an order. The only things it can change are the portfolios and watchlists in your own Tapetide account.

### Does it cover BSE-only and SME companies?

Yes. It covers about 8,000 NSE and BSE companies, SME listings included. Search by name, symbol, BSE code or ISIN.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `TAPETIDE_TOKEN is not set` on a tool call | The bridge starts without a token so tools can be listed, but calls need one. Add it to the `env` section of your MCP config |
| `Token refresh failed (401)` | Token expired. Generate a new one at [tapetide.com/settings/tokens](https://tapetide.com/settings/tokens) |
| `Rate limit exceeded` | Wait for reset (shown in error) or check usage at [tapetide.com/settings/tokens](https://tapetide.com/settings/tokens) |
| Server not responding | Ensure Python 3.10+ (`python3 --version`) or `uv` is installed |
| Slow first request | Normal — pre-authenticates on startup. Subsequent requests are fast |
| Network errors | Check internet. The bridge needs to reach `mcp.tapetide.com` |

Set `TAPETIDE_DEBUG=1` for detailed logging to stderr.

## Links

- **[tapetide.com](https://tapetide.com)** — Web platform
- **[tapetide.com/mcp](https://tapetide.com/mcp)** — MCP documentation & setup guide
- **[mcp.tapetide.com](https://mcp.tapetide.com)** — Remote MCP endpoint
- **[PyPI: tapetide-mcp](https://pypi.org/project/tapetide-mcp/)** — this package
- **[npm: tapetide-mcp](https://www.npmjs.com/package/tapetide-mcp)** — Node.js package ([source](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp))
- **[@tapetide_hq](https://x.com/tapetide_hq)** — X (Twitter)

## Development

```bash
uv venv && uv pip install -e . pytest
.venv/bin/pytest
python scripts/check_catalog_parity.py   # README catalog vs live tools/list
```

## Contributing

Issues and pull requests are welcome at [Tapetide-hq/nse-bse-indian-stock-market-data-mcp-python](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp-python/issues). For bugs, include the error message and your MCP client name/version.

## License

[MIT](./LICENSE) — free to use, modify, and distribute.

---

<p align="center">
  <sub>Built by <a href="https://tapetide.com">Tapetide</a> — India's AI-first stock research platform</sub>
</p>
