# WhaleRider

**Put your trading ideas to the test.**

Define a research hypothesis, turn it into inspectable trading rules, and backtest it on historical data. Review performance and drawdowns, trace results to individual trades, and compare runs in WhaleRider Lab or in your AI client through MCP. Every plan includes both.

[Researcher’s Zone](https://whalerider.org/docs) · [Connect an AI client](https://whalerider.org/docs#ai-connect) · [Open Lab](https://whalerider.org/) · [Explore sample reports](https://whalerider.org/#report-gallery)

## Researcher’s Zone

Use the website reference to check what goes into a backtest and how to read its results.

| Area | Official documentation |
| --- | --- |
| Get started | [Run your first backtest](https://whalerider.org/docs#first-backtest) · [Sign-in and access keys](https://whalerider.org/docs#access) · [VS Code plugin](https://whalerider.org/docs#vscode) |
| Authoring | [Artifact model](https://whalerider.org/docs#artifacts) · [Data domains](https://whalerider.org/docs#domains) · [Indicators, signals, and criteria](https://whalerider.org/docs#logic) · [Risk and allocation](https://whalerider.org/docs#risk) |
| Reference | [Simulation](https://whalerider.org/docs#simulation) · [Results and analysis](https://whalerider.org/docs#results) |

## Research in your AI client

Connect WhaleRider in ChatGPT, Claude, Grok, or another client with remote MCP support. Use your workspace access key on WhaleRider’s authorization page. [Connection guide](https://whalerider.org/docs#ai-connect)

```text
https://mcp.whalerider.org
```

- **Describe your strategy.** Create and validate trade plans, risk policies, strategies, and simulations as editable YAML.
- **Run a backtest.** Start a deterministic or shuffled run and check its status.
- **Review the results.** Open scorecards, equity curves, and return charts. Use trade details, the daily ledger, and comparisons to investigate what drove the results. Compatible clients display the native reports as MCP Apps.

## MCP report gallery

These static reports use the Strong Buy Transition backtest completed in WhaleRider on December 22, 2026. The deterministic run covered January 2019 through June 2026 and started with $100,000. The WhaleRider run ID is `6b2a5254873006b001134806`.

[Explore the interactive report gallery](https://whalerider.org/#report-gallery)

![Strong Buy Transition performance scorecard](assets/report-gallery/summary.svg)

<details>
<summary>Equity, annual performance, monthly returns, and market exposure</summary>

![Strong Buy Transition marked equity and SPY benchmark](assets/report-gallery/equity.svg)

![Strong Buy Transition annual returns](assets/report-gallery/annual.svg)

![Strong Buy Transition monthly return heatmap](assets/report-gallery/monthly.svg)

![Strong Buy Transition daily gross market exposure](assets/report-gallery/market-exposure.svg)

</details>

<details>
<summary>Trades, returns, ticker P&L, and stock selection</summary>

![Strong Buy Transition sample trades](assets/report-gallery/trades.svg)

![NTES candlesticks with Strong Buy Transition entry and exit markers](assets/report-gallery/trade-0.svg)

![Strong Buy Transition net trade-return distribution](assets/report-gallery/trade-distribution.svg)

![Largest gains and losses by ticker for Strong Buy Transition](assets/report-gallery/stock-pnl.svg)

![Strong Buy Transition stock selection versus randomized controls](assets/report-gallery/selection.svg)

</details>

<details>
<summary>Ledger and daily snapshots</summary>

![Strong Buy Transition opening account ledger](assets/report-gallery/ledger.svg)

![Strong Buy Transition daily account snapshots for June 2026](assets/report-gallery/daily-account-snapshots.svg)

![Strong Buy Transition daily position snapshots for June 2026](assets/report-gallery/daily-position-snapshots.svg)

</details>

## Plugins

The OpenAI and Claude packages live in [`plugins/`](plugins/README.md).
