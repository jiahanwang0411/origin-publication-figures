# Origin / OriginPro Workflow

Use the `originlab` MCP tools as the primary interface. Do not automate Origin through mouse coordinates or blind GUI clicks.

## Safety and connection

1. Inspect the source file outside Origin first.
2. Call `get_origin_info` before changing the Origin project.
3. If worksheets or graphs already exist, preserve them. Do not call `new_project` unless the user explicitly authorizes replacing the current project or the project is confirmed empty.
4. Use absolute Windows paths for import, export, and save operations.
5. Never close Origin before saving. After verification, use `release_origin` so the user can continue editing.

If the MCP tools are unavailable, explain that the Origin connection is not active. Confirm the `originlab` MCP registration and restart Codex if configuration has just changed. For connection diagnostics, use:

```powershell
C:\Users\1\.codex\originlab-mcp\.venv\Scripts\python.exe `
  C:\Users\1\.codex\skills\originlab-plot\scripts\check_originlab_mcp.py
```

Use `--full --output-dir <absolute-path>` for a smoke test. Do not force-clear a nonempty project.

## Build sequence

1. Import with `import_csv`, `import_excel`, or `import_data_from_text`.
2. Confirm rows, columns, labels, and types with `get_worksheet_info`.
3. Set X/Y roles with `set_column_designations`; add long names and units with `set_column_labels` when needed.
4. Create the graph with `create_plot`, `create_double_y_plot`, or another typed graph tool. Add extra series with `add_plot_to_graph`.
5. Apply the shared style: four spines, bottom/left inward ticks, no statistical grid, user typography, semantic colors, and non-overlapping legend/color bar.
6. Run a fit only after the raw-data plot is correct. Use `linear_fit`, `nonlinear_fit`, and `list_fit_functions` as applicable; report the fit function, range, parameter units, and goodness-of-fit.
7. Use `execute_labtalk` only when no typed tool covers a necessary operation. Keep the command narrow and verify the result afterward.
8. Export previews with `export_graph`.
9. Save an absolute path ending in `.opju` with `save_project`.
10. Verify the OPJU and every requested export exist and have nonzero size, then call `release_origin`.

Origin column indices are zero-based. A two-column XY worksheet normally uses `set_column_designations("XY")` and `create_plot(x_col=0, y_cols=[1], ...)`.

## Styling in Origin

- Treat `apply_publication_style` as a baseline, then apply the user's exact typography, axes, colors, legend, and export rules.
- Reuse one workbook/project for closely related plots when that improves editability, but keep book, sheet, graph, and layer names descriptive.
- Prefer one worksheet containing clean source columns and derived columns with transparent formulas. Do not overwrite raw imported columns.
- Record any data transform or fitted column in labels/notes so the OPJU remains auditable.

## Required completion report

Report the absolute OPJU path and size, each preview path and size, source data and selected columns, graph type, fit/transform/style decisions, and any limitation. A screenshot alone is not an Origin deliverable.
