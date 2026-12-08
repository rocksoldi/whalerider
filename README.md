# WhaleRider

**Put your trading ideas to the test.**

Define a research hypothesis, turn it into inspectable trading rules, and backtest it on historical data. Review performance and drawdowns, trace results to individual trades, and compare runs in WhaleRider Studio or your AI client.

[Researcher’s Zone](https://whalerider.org/docs) · [Connect an AI client](https://whalerider.org/docs#ai-connect) · [Open Studio](https://whalerider.org/) · [Explore sample reports](https://whalerider.org/#report-gallery)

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

## Pivot Spring

Can financially strong Nasdaq-100 stocks recover after breaking below monthly support? Pivot Spring combines point-in-time index membership, fundamental filters, and a staged recovery rule. The screenshots follow the recorded Studio sample run from its scorecard to individual trades and show how it compares with Dip Reversion over the same period.

[Explore the interactive reports](https://whalerider.org/#report-gallery) · [View the Pivot Spring definitions](examples/pivot-spring/README.md)

![Pivot Spring performance scorecard](assets/report-gallery/summary.png)

<details>
<summary>Equity, annual performance, and monthly heatmap</summary>

![Pivot Spring marked account equity](assets/report-gallery/equity.png)

![Pivot Spring annual performance](assets/report-gallery/annual.png)

![Pivot Spring monthly performance heatmap](assets/report-gallery/monthly.png)

</details>

<details>
<summary>Trade list, candlesticks, returns, and stock selection</summary>

![Pivot Spring trade list](assets/report-gallery/trades.png)

![AAPL candlestick chart with Pivot Spring entry and exit markers](assets/report-gallery/trade-0.png)

![Pivot Spring trade-return distribution](assets/report-gallery/trade-distribution.png)

![Pivot Spring stock selection against a randomized control](assets/report-gallery/selection.png)

</details>

<details>
<summary>Ledger and daily snapshots</summary>

![Pivot Spring account ledger](assets/report-gallery/ledger.png)

![Pivot Spring daily account snapshots](assets/report-gallery/daily-account-snapshots.png)

![Pivot Spring daily position snapshots](assets/report-gallery/daily-position-snapshots.png)

</details>

<details>
<summary>Trade plan and market data</summary>

![WhaleRider’s Pivot Spring trade plan viewer](assets/report-gallery/trade-plan.png)

![AAPL price candles from the Pivot Spring trade window](assets/report-gallery/ticker-series.png)

</details>

<details>
<summary>Pivot Spring and Dip Reversion comparison</summary>

![Pivot Spring and Dip Reversion comparison scoreboard](assets/report-gallery/compare-summary.png)

![Pivot Spring and Dip Reversion equity comparison](assets/report-gallery/compare.png)

![Pivot Spring and Dip Reversion annual performance comparison](assets/report-gallery/compare-annual.png)

![Pivot Spring and Dip Reversion monthly performance comparison](assets/report-gallery/compare-monthly.png)

![Pivot Spring and Dip Reversion performance distribution](assets/report-gallery/compare-distribution.png)

</details>

## Plugins

The OpenAI and Claude packages live in [`plugins/`](plugins/README.md).
