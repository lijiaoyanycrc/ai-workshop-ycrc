# AI Workshop: Hands-on Exercises (YCRC)

Exercises for the Yale Center for Research Computing (YCRC) workshop on using AI coding assistants for research computing. Each folder is a self-contained exercise with its own README containing detailed instructions.

| Exercise | Topic | You will practice |
|---|---|---|
| [ex1-slurm](ex1-slurm/) | Running Python on the cluster with Slurm | Submitting a batch job, reading its output and error logs, and fixing a failing job |
| [ex2-skill](ex2-skill/) | Plotting scientific figures with a skill | Using a project skill to make consistent, publication-style plots |
| [ex3-temperature](ex3-temperature/) | Analyzing a larger dataset with the assistant of an agent | Planning an analysis, handling missing data, aggregating time series, and auditing results |

## Prerequisites

- A YCRC Bouchet account

## Getting started

Clone the repository:

```bash
git clone <repo-url> ai-workshop-ycrc
cd ai-workshop-ycrc
```

Then open an exercise folder and follow its README.

> **Important:** The skills for ex2 and ex3 are stored in each exercise's own `.claude/skills/` folder. Start Claude Code **from inside the exercise folder** (for example `cd ex2-skill && claude`) so it can find the skill.

## Repository layout

```
ai-workshop-ycrc/
├── ex1-slurm/          # Slurm batch job exercise
├── ex2-skill/          # Figure plotting skill exercise
└── ex3-temperature/    # Temperature analysis skill exercise
```
