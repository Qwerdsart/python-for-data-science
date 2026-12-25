# Interactive California Housing Explorer

## Initial Plan

Build a fresh implementation from the requirements in the notebook's designated Calculation function and HOMEWORK INTERFACE cells. Do not reuse the previous implementation or previous plan content. Use the supplied California outline as the geographic background.

1. Implement `summarize_cells(frame, age_range=None, income_range=None, cell_size=0.25)` with numerical helpers in the Calculation function cell. Use origin `(-125, 32)`, a default 0.25-degree rectangular grid, and domain `[-125,-114) x [32,42.5)`. Include lower cell edges and exclude upper edges. Return only occupied cells with `ix`, `iy`, `n`, and median housing value in USD; preserve the input.
2. Add inclusive `HouseAge` and `MedInc` filters combined with AND, defaulting to the full data range. Keep `cell_size` configurable as provided, while the map always uses 0.25 degrees.
3. Build an ipywidgets/ipympl interface with a geographic median-price heatmap clipped to land, a visible supplied boundary, uncolored empty cells, and a color scale fixed to full-dataset housing-value minimum and maximum. Label the color bar in USD and income in the original dataset units.
4. Add live range controls, selected-observation count, and click details with cell bounds and current-filter median. Handle empty cells and outside-grid clicks, refresh details when filters change, and clear stale selection details.
5. Add Reset to restore full filter ranges, full map extent, and cleared selection while keeping standard pan/zoom controls available.
6. Verify calculations, boundary semantics, input preservation, UI callbacks, empty selections, clicks, fixed color scale, and Reset on an independent small fixture and the full CSV.
7. After implementation, append a concise implementation summary, actual checks performed, and remaining limitations below this initial plan.

## Reviewed Design Decisions

- Use ipywidgets range controls displayed with the ipympl Matplotlib map.
- Allow caller-supplied `cell_size` for the calculation function, defaulting to 0.25; the explorer uses the required fixed 0.25-degree grid.

## Implementation Summary

- Rebuilt the calculation and numerical helpers in the Calculation function cell, and rebuilt `launch_explorer` in the HOMEWORK INTERFACE cell using ipywidgets and ipympl.
- Added the land-clipped median heatmap, full-data USD color limits, live inclusive filters, click selection/details, count status, and Reset while retaining map pan/zoom.
- Regenerated the default and HouseAge 20-40 / MedInc 3-6 snapshots.

## Checks Performed

- Validated the notebook schema and parsed the fresh calculation and interface cells.
- Tested exact grid edges and upper domain bounds, zero-based indices, inclusive AND filters, USD medians, empty results, configurable cell size, and input immutability on a small fixture.
- Exercised the widget defaults and updates, fixed color scale, populated/empty/outside clicks, zero-selection status, current-filter details, Reset, map extent, and input immutability.
- Confirmed the full CSV yields 20,640 observations in 518 occupied cells; the 20-40 / 3-6 filters select 5,775 observations.
- Generated and visually checked `outputs/map_default.png` and `outputs/map_filtered.png`.

## Remaining Limitations

- The supplied Census outline is coarse and modern, rather than historical block-group polygons. The heatmap aggregates block-group observations to rectangular grid cells.

## Important note

- This work was originally completed before I realized the plan needed to be saved. I then wrote the plan and re-ran the implementation from scratch, though it still builds on context from the earlier pass.
- Hopefully this is not a major issue. 