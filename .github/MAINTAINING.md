# Keeping the public presence aligned

The public website is the source for product guides, access, and availability. This repository houses the plugin packages, portable examples, and screenshot gallery.

## Repository settings

The intended About description, homepage, topics, and social-preview asset are recorded in [repository.json](repository.json). GitHub does not apply this file automatically.

After publishing the repository content, apply the description and homepage through the repository's About settings. Replace the topics with the list in the JSON file. Upload [the WhaleRider social preview](../assets/whalerider-social-preview.jpg) under repository **Settings → General → Social preview**.

If using GitHub CLI, the description and homepage can also be set with the following command.

```text
gh repo edit rocksoldi/whalerider --description "WhaleRider documentation, example strategies, and backtest reports for systematic trading research." --homepage "https://whalerider.org/docs"
```

## Content updates

When the website changes, review these items together.

| Website change | Repository files to review |
| --- | --- |
| Product description or brand | README, social preview, repository metadata |
| Access flow or MCP endpoint | README links to the official documentation |
| Strategy or simulation definitions | Example YAML and setup packages |
| Lab reports or MCP capabilities | README gallery and links to the sample reports |

Link to current pricing rather than repeating a price in this repository. Client setup menus should remain in the clients' current documentation rather than being frozen here.

## Assets and examples

The logo and social preview use the website's brand assets. The README gallery uses screenshots from actual backtest reports.

The example folders mirror the selected source folders in WhaleRider's `Docs/Strategies` directory. Update the YAML and its matching `.wrpkg` setup package together. Preserve the artifact names and their references.

Check local links and image paths before publishing. For changes to example definitions, compile the trade plan and risk policy, then compile the strategy and simulation using the names in the example YAML. Local compilation is sufficient for documentation validation.
