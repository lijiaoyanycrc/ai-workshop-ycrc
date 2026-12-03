---
name: temperature-plotting
description: Aggregate daily high and low temperature data and create consistent weekly, monthly, seasonal or annual temperature plots. Use when asked to visualize temperature patterns or compare seasonal temperature trends.
---

# Temperature plotting

1. Read `data/README.md` for dataset documentation. Read the first line of the CSV as the authoritative unit metadata, in the format `# temperature_unit: <unit>`. Parse the value after the colon before loading the data table. The header is on line 2; use `pandas.read_csv(path, skiprows=1)` after validating the metadata. Recognize Celsius (°C) and Fahrenheit (°F); if the unit is missing, unsupported or conflicts with documentation, ask the user before proceeding. Load the accompanying [research.mplstyle](research.mplstyle) using Matplotlib (resolve the path relative to the skill directory). Preserve the declared unit during calculations and aggregation; do not convert unless explicitly requested.
2. Inspect dates, units, duplicate records, missing observations, and whether TMAX is at least TMIN when both are available. Report anomalies without editing source data.
3. Use the approved PLAN.md for metrics, dates, seasons, completeness thresholds, and trend methods. Ask for missing methodological choices rather than silently inventing them.
4. Estimated daily mean is (TMAX + TMIN)/2 and requires both values. For separate high and low averages, use valid observations for each metric unless the approved plan specifies paired observations. Report counts and denominators.
5. Aggregate directly from daily observations (do not average unweighted monthly or weekly averages). Weekly: Monday–Sunday, identify by week start date. Monthly: calendar year and month. Seasonal: MAM, JJA, SON, DJF unless the plan specifies otherwise; assign December to the following winter year. Annual: calendar year.
6. Identify incomplete boundary periods and missing data, including absent dates by comparison with the expected daily calendar. Distinguish observed from imputed values, report both counts separately, and follow the approved plan for any reconstruction. Apply approved completeness criteria per metric using expected calendar days, including leap days. Do not silently interpolate. Distinguish partial periods from complete periods. Keep missing periods visible as gaps in time series.
7. Create equivalent figures at requested temporal resolutions using the same style, metric colors and units. Use true chronological dates; for seasonal comparisons use season year. Label the y-axis dynamically using the declared unit, e.g., `Temperature (°C)` for Celsius or `Temperature (°F)` for Fahrenheit and clearly identify the aggregation resolution, time period and synthetic data status. Include trend lines only when approved/requested. Use readable date ticks, comparable axis limits where appropriate, and preserve the 4:3 canvas (avoid tight cropping).

   Series styles (when comparing metrics):
   - Minimum: blue `#0072B2`, solid, circle.
   - Maximum: orange `#D55E00`, dashed, square.
   - Mean: green `#009E73`, dash-dot, triangle.
   - For season comparisons: spring `#009E73`, summer `#D55E00`, autumn `#E69F00`, winter `#0072B2`. Use panels or distinct line styles when comparing both season and metric.
   - Use markers sparingly on dense time series. Trend lines should be distinguishable from observations and clearly labeled. Save PNG (300 DPI) and vector PDF with transparent backgrounds. Move the legend if it obscures data.
8. Save runnable scripts in scripts/, aggregated tables including counts and coverage in results/, and figures in figures/. Use descriptive filenames containing metric, resolution and period.
9. Verify a sample of aggregation calculations independently and record checks in AUDIT.md. Clearly label outputs as synthetic data.
