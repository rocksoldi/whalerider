# Keeping the public presence aligned

The public website is the source for product guides, access, and availability. This repository houses the plugin packages, portable examples, and screenshot gallery.

## Repository settings

The intended About description, homepage, topics, and social-preview asset are recorded in [repository.json](repository.json). GitHub does not apply this file automatically.

After publishing the repository content, apply the description and homepage through the repository's About settings. Replace the topics with the list in the JSON file. Upload [social-preview.png](../assets/social-preview.png) under repository **Settings → General → Social preview**.

If using GitHub CLI, the description and homepage can also be set with:

```text
gh repo edit rocksoldi/whalerider --description "Systematic trading research with WhaleRider Studio and MCP. Explore the Researcher’s Zone, inspect strategy definitions, and compare backtest results." --homepage "https://whalerider.org/"
```

## Content updates

When the website changes, review these items together:

| Website change | Repository files to review |
| --- | --- |
| Product description or brand | README, social preview, repository metadata |
| Access flow or MCP endpoint | README links to the official documentation |
| Schema | Example YAML |
| Studio reports or MCP capabilities | README gallery and links to the sample reports |
| Product scope | README footer and product descriptions |

Link to current pricing rather than repeating a price in this repository. Client setup menus should remain in the clients' current documentation rather than being frozen here.

## Assets and evidence

The logo is copied from the website's brand asset. Hero and session SVGs use the website's light and dark color tokens. SVGs are the editable sources; the social preview is a 1280 × 640 PNG.

The featured annual-return bars are drawn from the CSV files in the example directories. Do not replace them with illustrative performance curves. Preserve losses alongside gains, and show the historical period and drawdown with the return.

Example YAML is adapted from the website's published session definitions. Trade-plan and risk-policy logic is preserved. Strategy and simulation references are replaced with explicit workspace-ID placeholders. Historical run IDs appear only in the session notes as provenance.

Check local links before publishing. For changes to example definitions, compile the trade plan and risk policy, then compile the strategy and simulation using the names in the example YAML. Local compilation is sufficient for documentation validation.
