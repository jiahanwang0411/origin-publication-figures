---
name: origin-publication-figures
description: Create, revise, reproduce, and audit publication-grade scientific data figures in the user's established style, including editable Origin/OriginPro OPJU projects. Use for line, J-V, retention, bar, sensitivity, spatial-map, and multi-panel figures, especially when the user asks to connect to Origin, redraw data in Origin, or preserve source-to-figure traceability.
---

# Origin Publication Figures

Turn data into a scientifically defensible figure package, not merely an attractive image. Preserve the user's requested plot type and tool choice. If the request explicitly mentions Origin, OriginPro, or `.opju`, the editable Origin project is a required deliverable.

## Route the Work

- Use OriginLab MCP tools for any explicit Origin/OPJU request and for ordinary editable line, scatter, bar, double-Y, or fitted plots.
- Use Python/Matplotlib when no Origin deliverable is requested and the figure needs complex multi-panel composition, irregular spatial maps, or deterministic batch generation.
- A Python preview may help settle layout before rebuilding in Origin, but it never substitutes for the requested OPJU.
- Inspect source data before plotting. Resolve header rows, units, numeric columns, missing values, X/Y roles, grouping, and the scientific claim. Infer obvious choices; ask only when an unresolved choice would materially change the result.

Read [references/style-and-chart-rules.md](references/style-and-chart-rules.md) for styling or choosing a plot form. Read [references/origin-workflow.md](references/origin-workflow.md) whenever Origin is required. Read [references/provenance-and-qa.md](references/provenance-and-qa.md) for publication packages, revisions, proxies, or final acceptance.

## Figure Contract

Before building a nontrivial figure, establish:

1. scientific question and one dominant claim;
2. source file, sheet, columns, units, filters, and transformations;
3. figure archetype and panel evidence order;
4. semantic color mapping that remains stable across related figures;
5. target physical size and output formats;
6. caveats: measured, simulated, fitted, extrapolated, proxy, or illustrative.

For multi-panel figures, prefer an evidence chain such as protocol/design → mechanism or spatial field → quantitative extraction → device outcome → robustness. Each panel must add distinct evidence.

## Fixed Visual Defaults

Apply unless the user explicitly overrides them:

- Nature-like, restrained scientific layout; English labels by default.
- Times New Roman for English; SimSun/Songti equivalent for Chinese.
- Font target 16–20 pt on ordinary plotting canvases. For an exact compact journal layout, scale typography for legibility at final physical size and visually verify it instead of enforcing a raw point value blindly.
- Four visible axis spines; ticks only on bottom and left; ticks point inward.
- No grid lines on line, scatter, bar, or other statistical charts.
- White background; concise labels with units; consistent line, marker, and spine weights.
- Legends and color bars occupy unused whitespace or sit just outside the axes; never overlap data or labels.
- Use stable semantic colors, not a fresh palette per panel. Default project mapping: 1% composition blue `#0F4D92`; 5% composition teal `#058477`; initial state gray `#A8A8A8`; degraded/hotspot state red `#B64342`; secondary mechanisms gold `#C28518` and violet `#7C5AA6`; text/axes `#171717`.
- Export editable SVG/PDF and 600 dpi PNG/TIFF when the format supports it. Preserve SVG text and use TrueType text in PDF when possible.
- Typical widths: 92–150 mm for standalone or single-/mid-column figures; 183 mm for double-column composites.

## Scientific Integrity

- Plot from inspectable source data, not from screenshots or manually inferred points when raw data exist.
- Never invent missing series, categories, uncertainty, compositions, cycles, or validation matrices.
- Distinguish missing, NaN, true zero, near-zero, and nonzero values. Do not render an empty bar and imply it is zero.
- Label any proxy, compact-model result, fitted quantity, extrapolation, or illustrative schematic directly in the package and caption notes.
- Pair field maps or qualitative images with a quantitative extraction or explicit measurable conclusion.
- Use shared axis or color scales for comparisons unless a different scale is scientifically necessary and clearly disclosed.
- Keep the legend synchronized with visible plotted objects; remove duplicates and never include an unplotted entry.

## Deliverables

For an Origin job, deliver and verify:

- editable `.opju` project;
- exported preview(s), normally SVG/PDF plus 600 dpi PNG or TIFF;
- source path and selected X/Y columns;
- plot type, transformations, fits, scale choices, and semantic color mapping;
- warnings, proxies, fallbacks, or unsupported details.

For a publication package, also provide a source-data index and QC summary when the scope contains multiple figures or a final submission set. Do not claim completion if a required file is absent, empty, visually broken, or based on undisclosed proxy data.
