# Exercise 5: Temperature data project

Work through a two-part project on 30 years of daily temperature data with the help of an agent and a project skill:

- **Part 1: Data cleaning.** Check the data and document its problems before any analysis.
- **Part 2: Data analysis.** Plan and run the analysis, then audit the results.

## Files

| File | Description |
|---|---|
| [.claude/skills/temperature-plotting/SKILL.md](.claude/skills/temperature-plotting/SKILL.md) | Project workflow: unit checks, data-quality checks, weekly/monthly/seasonal/annual aggregation, handling of gaps, figure styles and audit steps |
| [.claude/skills/temperature-plotting/research.mplstyle](.claude/skills/temperature-plotting/research.mplstyle) | Matplotlib style file |
| [data/README.md](data/README.md) | Dataset documentation |
| `data/nyc_daily_temperature_synthetic.csv` | About 10,700 days of **synthetic** NYC-style daily high/low temperatures in °C, from 1994-12-01 to 2024-12-31 |

## Data format

- Line 1: unit metadata (`# temperature_unit: Celsius`)
- Line 2: column header (`DATE,TMAX,TMIN`)
- Line 3 onward: daily observations

The data includes blank values and missing dates on purpose. See [data/README.md](data/README.md) for details.

## Getting started

Start Claude Code **in this folder** so it finds the skill:

```bash
cd ex5-research-project
claude
```

## Part 1: Data cleaning

**Goal:** Know exactly what is in the data, and what is missing or wrong, before analyzing it. Never edit the original CSV.

1. Ask the agent to check the data, for example:

   ```
   Check data/nyc_daily_temperature_synthetic.csv for data-quality problems. Do not modify the original file.
   Write a report to results/data_quality.md.
   ```

2. Review the report. It should cover:
   - The declared unit (line 1) and whether it matches `data/README.md`
   - Missing values in TMAX and TMIN, counted separately
   - Missing dates, found by comparing against the full daily calendar from 1994-12-01 to 2024-12-31
   - Duplicate dates
   - Days where TMAX is lower than TMIN
   - Periods at the start and end of the data that are incomplete

3. Decide with the agent how each problem should be handled in Part 2 (for example, exclude it, flag it, or require a minimum number of valid days per period). Do not let the agent fill in missing values unless you have agreed on a method.

## Part 2: Data analysis

**Goal:** Turn the daily data into weekly, monthly, seasonal and annual summaries and figures, using the decisions from Part 1.

1. **Plan:** Ask the agent to propose a `PLAN.md` covering the metrics, analysis period, season definitions, completeness thresholds and whether to show trend lines. Review it, ask for changes if needed, and approve it.
2. **Run:** Ask the agent to carry out the plan, for example:

   ```
   Following PLAN.md, plot seasonal mean temperatures for 1995–2024.
   ```

3. **Audit:** Ask the agent to check a sample of its calculations independently and record the checks in `AUDIT.md`.

### Outputs

| Path | Contents |
|---|---|
| `PLAN.md` | The approved analysis plan |
| `scripts/` | Runnable analysis scripts |
| `results/` | Data-quality report, and aggregated tables with counts and coverage |
| `figures/` | PNG (300 DPI) and PDF figures |
| `AUDIT.md` | Independent checks of a sample of the calculations |

### What to check

- That missing values, missing dates and incomplete periods were handled as agreed in Part 1
- That December is assigned to the following year's winter
- That the y-axis shows the unit (°C) and the figures are labeled as synthetic data
- That `AUDIT.md` contains checks you can reproduce
