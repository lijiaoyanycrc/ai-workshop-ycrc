# Synthetic temperature data

File: nyc_daily_temperature_synthetic.csv

| Column | Meaning | Unit |
|---|---|---|
| DATE | Calendar date (ISO format) | YYYY-MM-DD |
| TMAX | Daily maximum temperature | °C |
| TMIN | Daily minimum temperature | °C |

**CSV format:** Line 1 is metadata (`# temperature_unit: Celsius`); line 2 is the header (`DATE,TMAX,TMIN`); subsequent lines are observations. Read the unit from line 1 before loading the table (e.g., `pandas.read_csv(path, skiprows=1)`). No repeated unit column is needed.

**Temperature units:** TMAX and TMIN are stored directly in degrees Celsius (°C), not tenths of a degree. No conversion or scaling is required. Derived daily means and weekly, monthly, seasonal and annual temperature averages remain in °C.

Coverage: December 1, 1994 through December 31, 2024. Main analysis period: 1995–2024. December 1994 supports complete winter 1995; December 2024 cannot form a complete winter 2025 within this dataset.

Blank fields represent missing temperature values; absent DATE rows represent missing daily records. The expected daily calendar spans the full coverage stated above. Detect gaps by comparing against that calendar, not just by counting existing rows. The dataset includes scattered missing values, multi-day gaps, seasonal cycles, correlated daily variability, year-to-year variability, artificial long-term changes and short extreme events. The original synthetic series was generated with NumPy random seed 42; additional scattered and consecutive date gaps were introduced with a separate fixed seed. It contains no measured weather records. The generator is not included to avoid revealing the embedded patterns during the exercise.
