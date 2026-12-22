<p>
  <img src="assets/whalerider-logo.svg" alt="" width="56" height="56">
</p>

# WhaleRider

**Backtest your strategy. See where returns came from.**

Describe a trading idea in plain English and review the exact rules WhaleRider Lab runs. Compare results with an exposure-matched benchmark, inspect drawdowns, and trace performance to individual trades.

**[Open the Researcher’s Zone](https://whalerider.org/docs)** · [Run your first backtest](https://whalerider.org/docs#first-backtest) · [Example strategies](#example-strategies) · [Backtest reports](#backtest-reports)

## Researcher’s Zone

| What do you want to do? | Documentation |
| --- | --- |
| Get started | [Run your first backtest](https://whalerider.org/docs#first-backtest) · [Sign in and manage access keys](https://whalerider.org/docs#access) |
| Work with an AI client or editor | [Connect an AI client through MCP](https://whalerider.org/docs#ai-connect) · [Use the VS Code plugin](https://whalerider.org/docs#vscode) |
| Define a strategy | [Artifact model](https://whalerider.org/docs#artifacts) · [Trade plans](https://whalerider.org/docs#trade-plan) · [Universe](https://whalerider.org/docs#universe) · [Data domains](https://whalerider.org/docs#domains) |
| Specify the rules | [Measurements](https://whalerider.org/docs#measurements) · [Indicators, signals, and criteria](https://whalerider.org/docs#logic) · [Risk and allocation](https://whalerider.org/docs#risk) |
| Run and investigate a backtest | [Simulation settings](https://whalerider.org/docs#simulation) · [Results and analysis](https://whalerider.org/docs#results) |

## Example strategies

Download a `.wrpkg` file and use **Import setup** in [WhaleRider Lab](https://whalerider.org/?step=email-sign-in). Open the source folder to inspect the trade plan, risk policy, strategy, and simulation YAML.

| Strategy | What it tests | Setup |
| --- | --- | --- |
| [Dip Reversion](examples/DIP_REVERSION/) | Daily dip-reversion entries and exits with holding limits. | [Download package](examples/DIP_REVERSION/DIP_REVERSION_SIMULATION.backtest.wrpkg?raw=true) |
| [Weak IBS](examples/WEAK_IBS/) | Daily SPY entries when Internal Bar Strength and two-period RSI are both low. | [Download package](examples/WEAK_IBS/WEAK_IBS_SIMULATION.backtest.wrpkg?raw=true) |
| [Pivot Spring](examples/PIVOT_SPRING/) | A three-stage daily pivot spring entry with ratio filters. | [Download package](examples/PIVOT_SPRING/PIVOT_SPRING_SIMULATION.backtest.wrpkg?raw=true) |

## Backtest reports

Review a single run from scorecard to individual trade, or compare two strategies over the same period. [Open the interactive report gallery](https://whalerider.org/#report-gallery).

### Individual backtest

![Strong Buy Transition performance scorecard](assets/report-gallery/01-strong-buy-performance-scorecard.png)

<details>
<summary>Equity, annual returns, monthly returns, and market exposure</summary>

![Strong Buy Transition equity curve](assets/report-gallery/02-strong-buy-equity-curve.png)
![Strong Buy Transition annual returns](assets/report-gallery/03-strong-buy-annual-returns.png)
![Strong Buy Transition monthly returns](assets/report-gallery/04-strong-buy-monthly-returns.png)
![Strong Buy Transition market exposure](assets/report-gallery/05-strong-buy-market-exposure.png)

</details>

<details>
<summary>Stock selection, trade details, and account ledger</summary>

![Strong Buy Transition stock P&L](assets/report-gallery/06-strong-buy-stock-pnl.png)
![Strong Buy Transition stock selection versus its benchmark](assets/report-gallery/07-strong-buy-stock-selection-benchmark.png)
![Strong Buy Transition trade distribution](assets/report-gallery/08-strong-buy-trade-distribution.png)
![NTES trade chart with entry and exit markers](assets/report-gallery/09-strong-buy-ntes-trade.png)
![Strong Buy Transition account ledger](assets/report-gallery/10-strong-buy-ledger.png)

</details>

### Compare backtests

![Strong Buy Transition and Dip Reversion equity curves](assets/report-gallery/11-strong-buy-vs-dip-equity-curves.png)

<details>
<summary>Annual and monthly returns, scorecard, and performance distribution</summary>

![Strong Buy Transition and Dip Reversion annual returns](assets/report-gallery/12-strong-buy-vs-dip-annual-returns.png)
![Strong Buy Transition and Dip Reversion monthly returns](assets/report-gallery/13-strong-buy-vs-dip-monthly-returns.png)
![Strong Buy Transition and Dip Reversion comparison scorecard](assets/report-gallery/14-strong-buy-vs-dip-scoreboard.png)
![Strong Buy Transition and Dip Reversion performance distribution](assets/report-gallery/15-strong-buy-vs-dip-performance-distribution.png)

</details>

## Connect an AI client

Use WhaleRider through remote MCP to author definitions, run backtests, and open reports in compatible clients. [Follow the connection guide](https://whalerider.org/docs#ai-connect) or browse the [OpenAI and Claude plugin packages](plugins/README.md).

```text
https://mcp.whalerider.org
```
