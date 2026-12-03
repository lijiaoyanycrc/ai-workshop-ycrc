# Exercise 4: Plotting scientific figures with a skill

Use a Claude Code skill to make consistent, publication-style plots of simulation benchmark data. A skill stores detailed instructions, like the descriptive prompt in Exercise 3, so the agent applies them every time without you repeating them.

## Files

| File | Description |
|---|---|
| [.claude/skills/figure-plotting/SKILL.md](.claude/skills/figure-plotting/SKILL.md) | Plotting rules: 8×6 inch canvas, colorblind-friendly colors, line and marker styles, legend layout, and an ideal-scaling reference line |
| [.claude/skills/figure-plotting/research.mplstyle](.claude/skills/figure-plotting/research.mplstyle) | Matplotlib style file used by the skill |
| `data/nucleosome_runtime.csv` | Nucleosome simulation runtime vs. CPU cores (1–32) |
| `data/ribosome_runtime.csv` | Ribosome simulation runtime vs. CPU cores (1–64) |

## Data format

| Line | Contents |
|---|---|
| 1 | Figure title |
| 2 | x-axis label |
| 3 | y-axis label (with units) |
| 4 | Column header: `CPU_Cores,Baseline,Optimization_1,Optimization_2` |
| 5+ | Data |

## Task

1. Start Claude Code **in this folder** so it finds the skill:

   ```bash
   cd ex4-skill
   claude
   ```

2. Ask it to make the plots, for example:

   ```
   Plot the runtime scaling for data/nucleosome_runtime.csv and data/ribosome_runtime.csv.
   ```

3. Check the figures:
   - Both figures use the same style, colors and line styles.
   - The legend order is Baseline, Optimization 1, Optimization 2, then Ideal Scaling.
   - The x-axis is base-2 logarithmic with ticks at the core counts in the data.
   - A gray dotted `Ideal Scaling` reference line is included.

4. Compare the ribosome figure with the ones you made in Exercise 3. A short prompt plus the skill should match or improve on the descriptive prompt.
