# Exercise 3: Temperature analysis skill

Use a Claude Code skill to plan and carry out an analysis of 30 years of daily temperature data, including missing values, aggregation and an audit of the results.

## Files

| File | Description |
|---|---|
| [.claude/skills/temperature-plotting/SKILL.md](.claude/skills/temperature-plotting/SKILL.md) | Analysis workflow: unit checks, data-quality checks, weekly/monthly/seasonal/annual aggregation, handling of gaps, figure styles and audit steps |
| [.claude/skills/temperature-plotting/research.mplstyle](.claude/skills/temperature-plotting/research.mplstyle) | Matplotlib style file |
| [data/README.md](data/README.md) | Dataset documentation |
| `data/nyc_daily_temperature_synthetic.csv` | About 10,700 days of **synthetic** NYC-style daily high/low temperatures in °C, from 1994-12-01 to 2024-12-31 |

## Data format

- Line 1: unit metadata (`# temperature_unit: Celsius`)
- Line 2: column header (`DATE,TMAX,TMIN`)
- Line 3 onward: daily observations

The data includes blank values and missing dates on purpose. See [data/README.md](data/README.md) for details.

## Task

Start Claude Code in this folder:

```bash
cd ex3-temperature
claude
```

Then work in two steps.

1. **Plan:** Ask Claude to propose a `PLAN.md` covering metrics, analysis period, season definitions, completeness thresholds and whether to show trend lines. Review it, ask for changes if needed, and approve it.
2. **Run:** Ask Claude to carry out the plan, for example:

   ```
   Following PLAN.md, plot seasonal mean temperatures for 1995–2024.
   ```

## Outputs

| Path | Contents |
|---|---|
| `scripts/` | Runnable analysis scripts |
| `results/` | Aggregated tables, including counts and coverage |
| `figures/` | PNG (300 DPI) and PDF figures |
| `AUDIT.md` | Independent checks of a sample of the calculations |

## What to check

- How missing values, missing dates and incomplete periods were handled and reported
- That December is assigned to the following year's winter
- That the y-axis shows the unit (°C) and the figures are labeled as synthetic data
- That `AUDIT.md` contains checks you can reproduce
