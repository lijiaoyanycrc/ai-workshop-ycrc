# Workshop: AI Agents on Yale Clusters

This repo provides the hands-on exercises for the workshop on using coding agents for research computing. Each folder is a self-contained exercise with its own README containing detailed instructions.

| Exercise&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
|---|---|
| [ex1-slurm](ex1-slurm/) | **Troubleshooting a Slurm job**<br>Asking the agent to read the output and error logs of a failed batch job, explain why it failed, and propose a fix |
| [ex2-permission](ex2-permission/) | **Understanding permission modes**<br>Switching permission modes and deciding when the agent should ask before editing files or running commands |
| [ex3-prompt](ex3-prompt/) | **Writing descriptive prompts**<br>Comparing the results of a vague prompt and a detailed one, and seeing how context, constraints and the expected output change the result |
| [ex4-skill](ex4-skill/) | **Plotting scientific figures with a skill**<br>Using a project skill to make consistent, publication-style plots |
| [ex5-research-project](ex5-research-project/) | **Running a research project with an agent**<br>Working with an agent on 30 years of daily temperature data, in two parts:<br>*Part 1, data cleaning:* finding missing values, missing dates and anomalies, without changing the source data<br>*Part 2, data analysis:* planning the analysis, summarizing the data by week, month, season and year, plotting the results, and checking the calculations |

## Getting started

1. Log in to Bouchet and clone the repository:

   ```bash
   git clone https://github.com/ycrc/workshop_agenticAI.git
   cd workshop_agenticAI
   ```

2. Load the agent module:

   ```bash
   module load local-coding-agents
   ```

3. Allocate a compute node on the `agent` partition (4 hours, 8 GB of memory):

   ```bash
   salloc --partition=agent --time=04:00:00 --mem=8G
   ```

4. Once the session starts on the compute node, change into an exercise folder and launch Claude Code:

   ```bash
   cd ex1-slurm
   claude
   ```

   Then follow the README in that folder. To move to another exercise, exit Claude Code (`/exit`), `cd` into the next folder, and run `claude` again.

> **Important:** Always start Claude Code **from inside the exercise folder**. Exercises 4 and 5 include a skill stored in the folder's own `.claude/skills/` directory, and Claude Code only finds it when started there.

> **Note:** The compute node session ends after 4 hours or when you close the terminal. To continue, repeat steps 2–4.
