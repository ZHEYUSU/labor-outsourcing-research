# Figure Generation

I built two related workflows: shared inputs for research and comparison figures, and a runner for the figures selected for the manuscript.

## Shared inputs

I consolidated datasets into a long-format table retaining source, country, year, measure, definition, and variable information. I normalized country codes before resolving overlaps and applied explicit source precedence. Unsupported definitions remain unavailable rather than being silently replaced from a different source.

This integration brought existing research calculations into a common input structure and made the source of each figure's inputs easier to trace.

## Selected manuscript figures

I combined the selected figures into a runner that reads the current panel and auxiliary measures directly. Reusable plotting functions provide consistent styling, output names, and paired skill comparisons.

I implemented the project's sample rules:

- Use the nearest available year for cross-sectional comparisons, preferring the earlier year in a tie and marking non-target observations.
- Require exact endpoints for change comparisons.
- Require the relevant components for total or stacked shares.
- Use common vertical scales for paired skill plots and record correlations and sample sizes.

## Outcome and limitations

The runner supports consistent regeneration of selected figures without editing each plot separately. Auxiliary inputs are still prepared upstream. Nearest-year selection has no maximum-distance cutoff, so comparison dates can differ across countries. The plotted relationships are descriptive.
