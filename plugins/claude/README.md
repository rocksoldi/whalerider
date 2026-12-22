# WhaleRider plugin for Claude

![WhaleRider](assets/whalerider-icon.png)

WhaleRider is software for user-directed research and historical simulation of systematic trading strategies. This plugin connects Claude to the WhaleRider service, so you can go from an idea to a finished simulation in one conversation.

## What you can do

- Describe a strategy in plain language and have it turned into validated trade plans, risk policies, strategies, and simulations.
- Start historical simulation runs and follow them to completion.
- Review summaries, performance, drawdowns, and simulated trades.
- Explore annual returns, monthly heatmaps, equity curves, and trade charts.

## What WhaleRider can change in your workspace

Claude can request these actions through the plugin. The WhaleRider server carries them out using your workspace permissions.

- **Save and replace definitions.** WhaleRider can create and save research definitions, update saved definitions, and import definitions from a `.wrpkg` file you provide. An import can overwrite saved definitions with the same name and version when you request an overwrite.
- **Start and cancel backtests.** WhaleRider can start individual runs or queue batches. Backtests can use workspace simulation credits. Canceling a run removes its saved run data during cleanup. Canceling an active batch removes all its runs and results, including completed runs, and returns the batch credits after cleanup.
- **Delete runs and definitions.** WhaleRider can delete a finished run and its saved simulation data, or delete an entire batch and all its runs and data. If you have the required administrator permissions, WhaleRider can permanently delete saved definitions. A cascading deletion can remove a backtest setup and all its runs, or a strategy version and every backtest setup and run that depends on it. It can also remove the strategy's unused trade plan and risk policy if requested.
- **Post workspace notifications.** WhaleRider can post backtest status notifications in your workspace, including when a launch is rejected or unconfirmed, or when a batch is canceled.

## What the plugin contains

- `.mcp.json` declares one remote MCP server, `https://mcp.whalerider.org`, over HTTPS. Nothing runs on your computer. The server provides the tools for definitions, simulation runs, reports, and charts.

The plugin contains no scripts, hooks, or bundled executables. Claude sends tool inputs, such as research instructions, definition YAML, and package contents you choose to import, to the WhaleRider server above. The server can return saved definitions and their dependencies to Claude as a downloadable `.wrpkg` file.

## Getting started

1. Sign in to WhaleRider Lab and get your workspace access key. [Sign-in and access-key guide](https://whalerider.org/docs#access)
2. Install the plugin and approve the WhaleRider connection. You sign in on WhaleRider's own authorization page; never paste access keys into chat.
3. Ask, for example: "Create a trade plan for SPY that enters when IBS is below 0.1 and exits when it is above 0.8."

## Important notice

WhaleRider does not execute trades, place orders, provide investment recommendations, manage assets, or provide brokerage services. Historical and simulated results do not guarantee future results.

## Links

[Website](https://www.whalerider.org) · [Documentation](https://www.whalerider.org/docs) · [Real sessions](https://www.whalerider.org/sessions) · [Terms](https://www.whalerider.org/terms) · [Privacy](https://www.whalerider.org/privacy) · Support: whalerider@rocksoldi.com

WhaleRider © 2026 ROCKSOLDI LTD.
