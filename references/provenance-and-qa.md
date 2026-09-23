# Provenance and QA

## Source traceability

For a multi-figure or submission package, maintain a compact source index with at least:

- final figure and panel ID;
- source file, sheet/table, and source version;
- selected columns/variables and units;
- composition, cycle, bias, time point, or other filters;
- transformations, normalization, fitting, or interpolation;
- status: final, draft, proxy, illustrative, or manual-pending;
- caveat and supported claim.

Keep source tables unchanged. Store derived data separately and state the derivation. Copy or hash source files when a frozen package is required.

## Data checks

- Confirm numeric parsing, units, sort order, duplicate X values, missingness, and sample count.
- Classify missing, NaN, true zero, near zero, and nonzero values before charting.
- Verify that compared panels use compatible definitions, filters, and scales.
- Never promote a proxy, compact extrapolation, or nearest sampled operating point to direct measured evidence.
- If required source data are absent, omit the unsupported panel or mark it pending; do not fabricate a plausible replacement.

## Visual checks

- All requested files exist and have nonzero size.
- Preview is nonblank, uncropped, and legible at intended physical size.
- Panel labels are present once and ordered correctly.
- Four spines are visible; top/right ticks are absent; remaining ticks point inward.
- Labels include correct units; no grid appears on ordinary statistical charts.
- Legends/color bars do not overlap content, contain no duplicates, and match visible objects.
- Bar categories are nonempty and start at zero unless explicitly justified.
- Shared scales, color maps, interface guides, and geometry are consistent across comparison maps.
- Color-bar ticks/labels match linear or log normalization.
- SVG text remains editable; PDF text is preserved when supported; raster output is 600 dpi when requested.

## Scientific checks

- The figure answers its stated scientific question.
- Each panel supports a distinct part of the claim.
- Maps have a quantitative extraction or measurable conclusion.
- Experiment, simulation, fit, proxy, and extrapolation are visually and textually distinguishable.
- Captions state the essential conditions and do not overclaim causality.

## Acceptance rule

Do not report a figure as final when required outputs are missing, a legend refers to unplotted data, proxy status is undisclosed, scales are inconsistent without explanation, or visual inspection reveals clipping/overlap. Report the exact issue and the safest next action.
