# Brand and research assets

[← WhaleRider](../README.md)

- `whalerider-logo.svg`: the website's original brand mark.
- `hero-light.svg` and `hero-dark.svg`: earlier repository artwork.
- `hero-mobile-light.svg` and `hero-mobile-dark.svg`: a larger type layout for narrow screens.
- `pivot-spring-light.svg` and `pivot-spring-dark.svg`: recorded annual-return chart and full-run summary. The plotted source is [annual-returns.csv](../examples/pivot-spring/annual-returns.csv).
- `pivot-spring-mobile-light.svg` and `pivot-spring-mobile-dark.svg`: the recorded session summary for narrow screens.
- `social-preview.svg`: editable source for the 1280 × 640 repository social-preview image.
- `social-preview.png`: upload this PNG in GitHub's repository settings.
- [`report-gallery/`](report-gallery): WhaleRider MCP screenshots rendered with recorded Studio sample data and shown in the [README gallery](../README.md#pivot-spring).

Regenerate the four Pivot Spring SVGs with `node scripts/render-pivot-spring.mjs`. The generator checks the annual CSV against the [recorded result snapshot](../examples/pivot-spring/recorded-results.json), including the run ID and partial-year marker.

The README features the Pivot Spring scorecard from the Studio gallery recording. Its run is separate from the historical result used to generate the Pivot Spring SVGs.

Brand assets remain the property of ROCKSOLDI LTD.
