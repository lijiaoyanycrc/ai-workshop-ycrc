# Exercise 3: Writing descriptive prompts

See how much the result depends on the prompt. Give the agent the same task twice, once with a vague prompt and once with a descriptive one, and compare the results.

## Data

This exercise uses the ribosome benchmark data from Exercise 4: [../ex4-skill/data/ribosome_runtime.csv](../ex4-skill/data/ribosome_runtime.csv). It holds simulation runtime vs. CPU cores (1–64) for a baseline and two optimized versions. The first three lines are the figure title, x-axis label and y-axis label; the column header is on line 4.

## Task

1. Start Claude Code in this folder:

   ```bash
   cd ex3-prompt
   claude
   ```

2. **Vague prompt:** Ask:

   ```
   Plot ../ex4-skill/data/ribosome_runtime.csv
   ```

   Save the figure and note what the agent decided on its own (plot type, axis scales, labels, colors, file name and format).

3. **Descriptive prompt:** Start a new session (`/clear`) and ask:

   ```
   Plot the runtime scaling in ../ex4-skill/data/ribosome_runtime.csv.
   - Lines 1–3 are the title, x-axis label and y-axis label; use them verbatim. The table starts on line 4.
   - Plot each implementation (Baseline, Optimization 1, Optimization 2) as a separate line with markers.
   - Use a base-2 log x-axis with ticks at the core counts in the data, and a linear y-axis.
   - Add a gray dotted "Ideal Scaling" line: Baseline runtime on 1 core divided by the number of cores.
   - Use colorblind-friendly colors and an 8 × 6 inch figure.
   - Save the figure as ribosome_scaling.png (300 DPI) and the plotting code as plot_ribosome.py.
   - Report any missing or malformed values instead of guessing.
   ```

4. Compare the two figures side by side.

## What to check

- Which choices the agent made for you in the vague version, and whether they were the right ones
- Which details in the descriptive prompt changed the result the most
- What you would add to your own prompts: context about the data, constraints, the expected output, and how to handle problems

In Exercise 4 you will see how a **skill** can supply these details automatically, so you do not have to repeat them in every prompt.
