---
name: figure-plotting
description: Create consistent scientific figures using project-specific plotting standards. Use whenever asked to plot or visualize research data.
---

# Scientific Figure Plotting

## Input data format
For self-describing CSV files, read the first three lines as metadata:
- Line 1: figure title.
- Line 2: x-axis label.
- Line 3: y-axis label (including units).
- Line 4: CSV column headers; lines 5 onward: numerical data.
For runtime plots, use the metadata verbatim for the plot title and axis labels. Parse only the table starting at line 4 (for example, pandas read_csv with skiprows=3). Use the first column as numeric x values and each remaining column as a separate y series. Replace underscores with spaces in legend labels. For CPU core counts that double, use a base-2 logarithmic x-axis with ticks at the supplied core counts. For these benchmarks, always map Baseline to blue (#0072B2), solid, circle; Optimization 1 to orange (#E69F00), dashed, square; Optimization 2 to green (#009E73), dash-dot, triangle, regardless of column order. Derive literal tick labels dynamically from the supplied CPU core counts (including 64 when present); do not hard-code the tick range. Keep the y-axis linear unless requested otherwise. Inspect for missing or malformed values and report issues rather than guessing. For other data formats, inspect the file and determine labels from available context.

## Workflow
1. Inspect the input dataset, column names, units and missing values. Never modify original data or invent values.
2. Choose an appropriate plot for the user's scientific question. Generate plotting code as needed; no prewritten script is required.
3. Apply the `research.mplstyle` file alongside this skill (from the project root: `.claude/skills/figure-plotting/research.mplstyle`).
4. Label axes with meaningful names and units. Include a legend when multiple series are present.
5. Save and validate the outputs, then report their paths.

## Figure standards
- Canvas: 8 × 6 inches (4:3 aspect ratio).
- Figure and axes backgrounds: transparent.
- Font: Arial, falling back to DejaVu Sans if unavailable.
- Title: 16 pt; axis labels: 14 pt; tick labels and legend: 12 pt.
- Lines: 2 pt; markers: 6 pt.
- Colorblind-friendly palette, in order: `#0072B2`, `#E69F00`, `#009E73`, `#D55E00`, `#CC79A7`, `#56B4E9`.
- Distinguish series using line styles (solid, dashed, dash-dot, dotted) and marker shapes (circle, square, triangle, diamond), in addition to color.
- Remove top and right axis spines; disable gridlines.

## Legend style
- Position: upper right by default; adjust only if necessary to avoid overlapping plotted data.
- Font: Arial, falling back to DejaVu Sans; 12 pt, normal weight.
- Transparent background, no frame or border, no legend title.
- Single-column layout with one marker per legend entry.
- Line sample length: 2.5 times the font size; show both line style and marker.
- Use column names as labels, replacing underscores with spaces.
- For these benchmarks, always order entries as Baseline, Optimization 1, Optimization 2, regardless of input column order; append Ideal Scaling last when present.
- Keep colors, line styles, markers, and legend ordering consistent across figures.
- Apply the legend settings in `research.mplstyle`; explicitly set single-column layout and normal font weight in the generated plotting code.

## Ideal Scaling Reference
- Include a theoretical ideal scaling reference line in runtime plots for these benchmarks.
- Runtime: T_ideal(N) = T_original(1) / N, using the single-core runtime of the original implementation (the Baseline column). This is a reference for that implementation, not a universal lower bound for all implementations. If the reference is missing or invalid, report the issue rather than inventing a value.
- Derive CPU core counts from the input dataset.
- Color: gray (#808080); line style: dotted; line width: 1.5 pt; marker: none.
- Use exactly `Ideal Scaling` as the legend label, without any parenthetical qualifier. Place it last in the legend, after the three implementation entries.
- Explicitly set the reference line properties in the generated plotting code; do not change the standard data-series styles.
- Do not modify the original dataset.

## Output and validation
- Save each figure in `figures/` as transparent PNG only (300 DPI). Do not generate PDF, SVG, or other figure formats.
- Preserve exact canvas dimensions: PNG must be 2400 × 1800 pixels. Avoid `bbox_inches="tight"`; use layout adjustment instead.
- Check data accuracy, axis labels, units, legend readability, order, styling, and absence of overlap.
- Do not overwrite existing files without approval. Use a new descriptive filename when needed.
- Report generated files and any deviations from these standards.
