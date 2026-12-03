# Exercise 1: Troubleshooting a Slurm job

A short Python analysis was submitted as a batch job on the YCRC cluster, and it failed. Use Claude Code to read the job's logs, find out why it failed, and propose a fix. You do not need to submit any jobs: the batch script and the logs from the failed run are provided.

## Files

| File | Description |
|---|---|
| [slurm.sh](slurm.sh) | Batch script that requested 1 CPU, 1 GB of memory and 5 minutes on the `devel` partition, loaded `miniconda`, and ran the analysis |
| [analysis.py](analysis.py) | Short NumPy script that prints the mean, standard deviation and maximum of a few measurements |
| [job-33118709.out](job-33118709.out) | Standard output from the failed run |
| [job-33118709.err](job-33118709.err) | Error output from the failed run |

## Task

1. Start Claude Code in this folder:

   ```bash
   cd ex1-slurm
   claude
   ```

2. Ask it to read the logs and explain why the job failed, for example:

   ```
   My Slurm job failed. Read slurm.sh, analysis.py and the job-33118709 output and error files, and explain what went wrong.
   ```

3. Ask it to propose a fix, for example by creating a conda environment that includes NumPy and activating it in `slurm.sh`.

4. Review the proposed changes before accepting them.

## What to check

- Did the agent find the actual error in `job-33118709.err` (`ModuleNotFoundError: No module named 'numpy'`)?
- Does its explanation match what `slurm.sh` does (it loads `miniconda` but never activates an environment that has NumPy)?
- Is the proposed fix something you would run on the cluster, and does it change only what is needed?
