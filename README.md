# origin-publication-figures

A skill for creating, revising, reproducing, and auditing **publication-grade scientific data figures** in an established, journal-ready style — including editable Origin/OriginPro (`.opju`) projects and matplotlib-based figures, with strict source-to-figure traceability.

Designed for line, J-V, retention, bar, sensitivity, spatial-map, and multi-panel figures, especially when the request mentions Origin, OriginPro, or `.opju`.

## What it does

- **Routes the work**: OriginLab MCP tools for editable Origin plots; Python/Matplotlib for complex multi-panel composition, spatial maps, or deterministic batch generation.
- **Enforces a fixed visual style**: Nature-like restrained layout, Times New Roman/SimSun typography, four spines with inward ticks, no grid lines, and a stable semantic color palette.
- **Guards scientific integrity**: plots from inspectable source data only, distinguishes missing/NaN/zero values, discloses proxies and fits, keeps legends synchronized with plotted objects.
- **Delivers auditable packages**: editable OPJU project + SVG/PDF + 600 dpi PNG/TIFF exports, source-data index, and QC summary for submission sets.

## Repository structure

```
├── SKILL.md                          # Skill definition: routing, figure contract, visual defaults, integrity rules, deliverables
├── agents/
│   └── openai.yaml                   # Agent interface config (display name, default prompt)
└── references/
    ├── style-and-chart-rules.md      # Plot-type-specific style rules and the semantic palette
    ├── origin-workflow.md            # Origin/OriginPro build sequence via originlab MCP tools
    └── provenance-and-qa.md          # Source traceability, data/visual/scientific checks, acceptance rule
```

## Usage

Point an AI coding agent (Codex, Kimi, or any MCP/Skill-compatible assistant) at this repository. When a figure request mentions Origin or `.opju`, the editable Origin project is a required deliverable; otherwise the skill chooses the right tool for the job.

## License

MIT — see [LICENSE](LICENSE).
