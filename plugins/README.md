# Plugins

WhaleRider is published to two directories. Each package is self-contained, because a directory
imports only the files inside its own folder.

| Folder | Directory | Manifest | MCP config |
| --- | --- | --- | --- |
| `claude/` | Claude | `.claude-plugin/plugin.json` | `.mcp.json` |
| `openai/` | ChatGPT | `plugin.json` | `mcp.json` |
| `shared/` | both | source of truth for the icon and LICENSE | n/a |

Both packages point at the same server, `https://mcp.whalerider.org`, and contain no skills.

## Keeping them in sync

Copies of the shared files live inside each package. When `shared/` changes, copy it over:

- `shared/icon.png` to `claude/.claude-plugin/icon.png`, `claude/assets/whalerider-icon.png`, `openai/assets/icon.png` and `openai/assets/logo.png`
- `shared/LICENSE` to `claude/LICENSE`

Keep the editable SVG icon in `shared/` only. The Claude directory rejects SVG files in
packages from organizations that Anthropic has not marked Verified; use PNG icons in
`claude/`.

## Packaging the OpenAI plugin

Zip the contents of `openai/` so that `plugin.json` sits at the ZIP root, then upload it at
https://platform.openai.com/plugins. Keep the ZIP outside the repository.

## OpenAI listing gallery

Enter these image URLs and example prompts in the gallery editor, in this order. The first prompt also serves as the default prompt in [the OpenAI manifest](openai/plugin.json).

| Image | Direct PNG | Example prompt |
| --- | --- | --- |
| Performance scorecard | [summary.png](https://raw.githubusercontent.com/rocksoldi/whalerider/main/assets/report-gallery/summary.png) | Show the performance scorecard for my latest completed backtest. |
| Equity curve | [equity.png](https://raw.githubusercontent.com/rocksoldi/whalerider/main/assets/report-gallery/equity.png) | Show the marked account equity curve for the Pivot Spring backtest. |
| Monthly returns | [monthly.png](https://raw.githubusercontent.com/rocksoldi/whalerider/main/assets/report-gallery/monthly.png) | Show a heatmap of monthly realized returns for the Pivot Spring backtest. |
| Run comparison | [compare.png](https://raw.githubusercontent.com/rocksoldi/whalerider/main/assets/report-gallery/compare.png) | Compare the equity curves of the Pivot Spring and Dip Reversion backtests on one chart. |
| Individual trade | [trade-0.png](https://raw.githubusercontent.com/rocksoldi/whalerider/main/assets/report-gallery/trade-0.png) | Show daily candlesticks for Pivot Spring’s AAPL trade entered on January 20, 2017, with entry and exit marked. |

The manifest also references these PNGs as expected outputs for the corresponding positive review cases.
