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

These static charts use WhaleRider MCP results from the Weak IBS and MFI Pullback backtests completed on December 21, 2026. The individual reports show Weak IBS. The comparison reports use the two runs' shared valuation period.

[Explore the interactive report gallery](https://whalerider.org/#report-gallery) · [View the Weak IBS definitions](examples/weak-ibs/README.md)

![Weak IBS performance scorecard](assets/report-gallery/summary.png)

<details>
<summary>Equity, annual performance, monthly returns, and market exposure</summary>

![Weak IBS marked account equity](assets/report-gallery/equity.png)

![Weak IBS annual performance](assets/report-gallery/annual.png)

![Weak IBS monthly performance heatmap](assets/report-gallery/monthly.png)

![Weak IBS market exposure and rolling beta against SPY](assets/report-gallery/market-exposure.png)

</details>

<details>
<summary>Trades, candlesticks, returns, ticker P&L, and stock selection</summary>

![Weak IBS trade list](assets/report-gallery/trades.png)

![SPY candlestick chart with Weak IBS entry and exit markers](assets/report-gallery/trade-0.png)

![Weak IBS trade-return distribution](assets/report-gallery/trade-distribution.png)

![Weak IBS net profit and loss by ticker](assets/report-gallery/stock-pnl.png)

![Weak IBS stock-selection report showing zero matched control entries](assets/report-gallery/selection.png)

</details>

<details>
<summary>Ledger and daily snapshots</summary>

![Weak IBS account ledger](assets/report-gallery/ledger.png)

![Weak IBS daily account snapshots](assets/report-gallery/daily-account-snapshots.png)

![Weak IBS daily position snapshots](assets/report-gallery/daily-position-snapshots.png)

</details>

<details>
<summary>Weak IBS and MFI Pullback comparison</summary>

![Weak IBS and MFI Pullback comparison scoreboard](assets/report-gallery/compare-summary.png)

![Weak IBS and MFI Pullback equity comparison](assets/report-gallery/compare.png)

![Weak IBS and MFI Pullback annual performance comparison](assets/report-gallery/compare-annual.png)

![Weak IBS and MFI Pullback monthly performance comparison](assets/report-gallery/compare-monthly.png)

![Weak IBS and MFI Pullback performance distribution](assets/report-gallery/compare-distribution.png)

</details>

## Plugins

The OpenAI and Claude packages live in [`plugins/`](plugins/README.md).
