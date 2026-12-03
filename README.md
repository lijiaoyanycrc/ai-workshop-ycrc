# AI Workshop: Hands-on Exercises (YCRC)

Exercises for the Yale Center for Research Computing (YCRC) workshop on using AI coding assistants (Claude Code) for research computing. Each folder is a self-contained exercise.

| Exercise | Topic | You will practice |
|---|---|---|
| [ex1-slurm](ex1-slurm/) | Running Python on the cluster with Slurm | Submitting a batch job, reading its output and error logs, and fixing a failing job |
| [ex2-skill](ex2-skill/) | Scientific figures with a Claude Code skill | Using a project skill to make consistent, publication-style plots |
| [ex3-temperature](ex3-temperature/) | Analyzing a larger dataset with a skill | Planning an analysis, handling missing data, aggregating time series, and auditing results |

## Prerequisites

- A YCRC cluster account (for ex1)
- [Claude Code](https://claude.com/claude-code) installed and signed in
- Python 3 with `numpy`, `pandas` and `matplotlib` (for ex2 and ex3)

Clone the repository:

```bash
git clone <repo-url> ai-workshop-ycrc
cd ai-workshop-ycrc
```

> **Important:** The skills for ex2 and ex3 are stored in each exercise's own `.claude/skills/` folder. Start Claude Code **from inside the exercise folder** (for example `cd ex2-skill && claude`) so it can find the skill.

---

## Exercise 1: Slurm batch job

**Files**

- [slurm.sh](ex1-slurm/slurm.sh): batch script that requests 1 CPU, 1 GB of memory and 5 minutes on the `devel` partition, loads `miniconda`, and runs the analysis
- [analysis.py](ex1-slurm/analysis.py): short NumPy script that prints the mean, standard deviation and maximum of a few measurements
- `job-33118709.out` / `job-33118709.err`: logs from an example run

**Run it**

```bash
cd ex1-slurm
sbatch slurm.sh
squeue --me                # check job status
cat job-<jobid>.out job-<jobid>.err
```

**Task:** The example run failed with `ModuleNotFoundError: No module named 'numpy'`. Ask Claude Code to read the logs, explain the error, and fix the job (for example by creating a conda environment that includes NumPy and activating it in `slurm.sh`). Then submit the job again.

---

## Exercise 2: Figure plotting skill

**Files**

- [.claude/skills/figure-plotting/SKILL.md](ex2-skill/.claude/skills/figure-plotting/SKILL.md): plotting rules (8×6 inch canvas, colorblind-friendly colors, line and marker styles, legend layout, ideal-scaling reference line)
- [research.mplstyle](ex2-skill/.claude/skills/figure-plotting/research.mplstyle): Matplotlib style file used by the skill
- `data/nucleosome_runtime.csv`, `data/ribosome_runtime.csv`: simulation runtime vs. number of CPU cores for a baseline and two optimized versions

**Data format:** Lines 1–3 hold the figure title, x-axis label and y-axis label. Line 4 is the column header (`CPU_Cores,Baseline,Optimization_1,Optimization_2`), and the data starts on line 5.

**Task:** Start Claude Code in `ex2-skill/` and ask it, for example:

```
Plot the runtime scaling for data/nucleosome_runtime.csv and data/ribosome_runtime.csv.
```

Check that both figures use the same style, colors and legend order and include the `Ideal Scaling` reference line.

---

## Exercise 3: Temperature analysis skill

**Files**

- [.claude/skills/temperature-plotting/SKILL.md](ex3-temperature/.claude/skills/temperature-plotting/SKILL.md): analysis workflow (unit checks, data-quality checks, weekly/monthly/seasonal/annual aggregation, handling of gaps, figure styles, audit steps)
- [research.mplstyle](ex3-temperature/.claude/skills/temperature-plotting/research.mplstyle): Matplotlib style file
- [data/README.md](ex3-temperature/data/README.md): dataset documentation
- `data/nyc_daily_temperature_synthetic.csv`: about 10,700 days of **synthetic** NYC-style daily high/low temperatures in °C, from 1994-12-01 to 2024-12-31

**Data format:** Line 1 is unit metadata (`# temperature_unit: Celsius`). Line 2 is the header (`DATE,TMAX,TMIN`). The data includes blank values and missing dates on purpose.

**Task:** Start Claude Code in `ex3-temperature/` and work in two steps:

1. **Plan:** Ask Claude to propose a `PLAN.md` covering metrics, analysis period, season definitions, completeness thresholds and whether to show trend lines. Review it and approve it.
2. **Run:** Ask Claude to carry out the plan, for example:

   ```
   Following PLAN.md, plot seasonal mean temperatures for 1995–2024.
   ```

The skill saves its output to:

| Path | Contents |
|---|---|
| `scripts/` | Runnable analysis scripts |
| `results/` | Aggregated tables, including counts and coverage |
| `figures/` | PNG (300 DPI) and PDF figures |
| `AUDIT.md` | Independent checks of a sample of the calculations |

Check how missing data and incomplete periods were handled, and confirm that the figures are labeled as synthetic data.

---

## Repository layout

```
ai-workshop-ycrc/
├── ex1-slurm/
│   ├── slurm.sh
│   ├── analysis.py
│   └── job-*.out / job-*.err
├── ex2-skill/
│   ├── .claude/skills/figure-plotting/
│   │   ├── SKILL.md
│   │   └── research.mplstyle
│   └── data/
│       ├── nucleosome_runtime.csv
│       └── ribosome_runtime.csv
└── ex3-temperature/
    ├── .claude/skills/temperature-plotting/
    │   ├── SKILL.md
    │   └── research.mplstyle
    └── data/
        ├── README.md
        └── nyc_daily_temperature_synthetic.csv
```
