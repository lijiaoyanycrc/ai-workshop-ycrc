# Exercise 1: Troubleshooting a Slurm job

A Python analysis was submitted as a batch job, and it failed. Ask the agent to read the job's logs, find out why it failed, and propose a fix. You do not need to submit any jobs: the batch script and the logs from the failed run are provided.

| File | Description |
|---|---|
| [slurm.sh](slurm.sh) | Batch script that loaded `miniconda`, and ran the analysis |
| [analysis.py](analysis.py) | NumPy script that prints the mean, standard deviation and maximum of a few measurements |
| [job-33118709.out](job-33118709.out) | Standard output from the failed run |
| [job-33118709.err](job-33118709.err) | Error output from the failed run |

A conda environment with NumPy, `ai-workshop`, has been created for this exercise. Use it in the fix instead of creating a new environment.

## Steps

1. Start Claude Code in this folder:

   ```bash
   cd ex1-slurm
   claude
   ```

2. Ask it to read the logs and explain why the job failed, for example:

   ```
   My Slurm job failed. Read slurm.sh, analysis.py and the job-33118709 output and error files, and explain what went wrong.
   ```

3. Ask it to propose a fix that uses the provided environment, for example:

   ```
   A conda environment named ai-workshop with NumPy already exists. Update slurm.sh to activate it before running analysis.py.
   ```

4. Review the proposed changes before accepting them.

## What to check

- Did the agent find the actual error in `job-33118709.err` (`ModuleNotFoundError: No module named 'numpy'`)?
- Does its explanation match what `slurm.sh` does (it loads `miniconda` but never activates an environment that has NumPy)?
- Does the fix activate `ai-workshop` in `slurm.sh` after `module load miniconda`, instead of creating a new environment or installing packages?
- Is the proposed fix something you would run on the cluster, and does it change only what is needed?
