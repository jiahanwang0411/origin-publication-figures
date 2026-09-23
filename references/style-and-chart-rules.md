# Style and Chart Rules

Use these rules selectively for the requested figure type. The goal is a clear scientific argument with consistent visual grammar.

## Shared style

- Keep semantic mappings fixed across a figure set: composition, cycle/state, mechanism, and control should not change colors between panels.
- Prefer a strong dark line with distinguishable markers for a small number of series. Add redundant line styles or marker shapes when grayscale readability matters.
- Use short panel labels (`a`, `b`, …) in the same upper-left relative position and weight.
- Reduce clutter before shrinking typography. Titles should state what is compared; conclusions belong in captions unless a short numeric callout materially aids reading.
- Use uncertainty bars only when a defensible uncertainty definition exists, and name it in the caption or notes.

## Line, time-series, J-V, and retention plots

- Use common limits for directly compared panels. For J-V comparisons, keep current direction/sign convention explicit and use the same voltage/current range across compositions when valid.
- Encode cycle progression with a perceptually ordered light-to-dark sequence; reserve composition colors for between-composition comparisons.
- Mark critical events, ramps, dwell windows, thresholds, or explicit-simulation ranges with restrained spans or dashed lines.
- When overlaying experiment and simulation, separate them with marker fill/shape as well as color and state what each represents.

## Bar, ablation, and contribution plots

- Start ordinary magnitude bars at zero. If a nonzero baseline is scientifically necessary, disclose it prominently.
- Preserve exact category order across related panels.
- Audit missing, NaN, true-zero, and near-zero values before plotting. Show a near-zero point with a marker, value label, or justified inset rather than an apparently empty category.
- Prefer absolute recovery or directly interpretable differences for primary evidence. Put normalized contributions with small-denominator or nonlinear-coupling sensitivity in supplementary/diagnostic status.
- Deduplicate legends and ensure every legend item has a visible plotted object.

## Sensitivity plots

- Use a sorted tornado/dot-range form when direction and magnitude matter.
- Identify the baseline and perturbation definition. Keep positive and negative effects visually distinct without relying only on red/green.
- Do not imply global sensitivity from a local perturbation study.

## Spatial maps and heat maps

- Use a continuous, perceptually ordered colormap. Avoid rainbow maps, decorative hatching, and dense guide lines.
- Use one shared scale and one shared external color bar for panels comparing the same variable. Record `vmin`, `vmax`, transform, and units.
- Use logarithmic normalization only for positive data spanning orders of magnitude; ensure color-bar labels and ticks describe the actual transform.
- Mark device interfaces or critical regions with thin, consistent guides. Keep repeated geometry, crop, aspect ratio, and interface positions identical.
- Prefer percentile-based clipping only when justified; disclose clipping and never hide scientifically important extrema.
- Pair a map with a profile, region statistic, hotspot fraction, correlation, maximum, integral, or retention penalty so the map supports a measurable conclusion.

## Multi-panel assembly

- Give the whole figure one dominant claim and assign each panel a distinct role.
- Use a shared visual hierarchy: panel labels, titles, axes, legends, color bars, and annotations should have consistent scale and spacing.
- Keep related panels adjacent. Place simulation maps next to the most comparable experiment or extracted metric.
- Avoid montage-by-default. A composite must read as an evidence sequence, not a contact sheet.

## Recommended semantic palette

| Meaning | Color |
|---|---|
| 1% composition / first comparison group | `#0F4D92` |
| 5% composition / preferred group | `#058477` |
| Initial or neutral state | `#A8A8A8` |
| Degraded state / loss / hotspot | `#B64342` |
| Secondary mechanism | `#C28518` |
| Additional mechanism | `#7C5AA6` |
| Text and axes | `#171717` |

Do not force this mapping onto a different scientific meaning when the user supplies an established palette.
