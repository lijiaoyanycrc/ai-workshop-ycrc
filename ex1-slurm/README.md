# Exercise 1: Troubleshooting a Slurm job

Run a short Python analysis as a batch job on the YCRC cluster, then use Claude Code to diagnose and fix a failing job.

## Files

| File | Description |
|---|---|
| [slurm.sh](slurm.sh) | Batch script that requests 1 CPU, 1 GB of memory and 5 minutes on the `devel` partition, loads `miniconda`, and runs the analysis |
| [analysis.py](analysis.py) | Short NumPy script that prints the mean, standard deviation and maximum of a few measurements |
| `job-33118709.out` / `job-33118709.err` | Logs from an example run |

## Run the job

```bash
cd ex1-slurm
sbatch slurm.sh
squeue --me                          # check job status
cat job-<jobid>.out job-<jobid>.err  # read the logs when the job finishes
```

## Task

The example run failed with:

```
ModuleNotFoundError: No module named 'numpy'
```

1. Start Claude Code in this folder (`claude`).
2. Ask it to read the logs and explain why the job failed.
3. Ask it to fix the job, for example by creating a conda environment that includes NumPy and activating it in `slurm.sh`.
4. Submit the job again and confirm that `job-<jobid>.out` shows the mean, standard deviation and maximum.
