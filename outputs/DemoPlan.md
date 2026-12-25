# Plan: MedHouseVal Count Histogram

## Problem and approach

The request is to provide `plot_price_histogram(frame, bins=20)` in the notebook's DEMO FUNCTION cell. The function is already implemented there, so retain its behavior and focus the work on verifying it meets the requested contract. Make only a necessary, targeted correction if verification reveals a mismatch.

## Todos

1. Inspect the histogram function and the housing CSV column/data shape.
2. Verify dollar conversion, count-based Matplotlib bars, returned figure/axes, and input preservation.
3. Run the notebook's focused demo/check and make any needed minimal correction.

## Notes

- `MedHouseVal` is expressed in units of USD 100,000; multiply by 100,000 for dollar-valued x-axis bins.
- Keep existing validation for positive integer `bins`, required column presence, and missing values.
- Avoid unrelated notebook changes.
