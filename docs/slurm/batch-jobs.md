# Batch jobs

Batch jobs are submitted with `sbatch`. You describe what you need (time, memory, CPUs), and Slurm schedules it.

## Example: CPU batch job

Create a script, e.g. `job.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=my_python_job
#SBATCH --output=/scratch/%u/%x_%j.out
#SBATCH --error=/scratch/%u/%x_%j.err
#SBATCH --time=01:00:00        # Max walltime (hh:mm:ss)
#SBATCH --mem=10G              # Memory per job
#SBATCH --cpus-per-task=4      # Number of CPUs
#SBATCH --partition=winston    # Default partition (optional)

source ~/miniconda3/etc/profile.d/conda.sh
conda activate py311

python my_script.py
```

The two `conda` lines load your Python environment (see **Software → Miniconda**).

Submit it:

```bash
sbatch job.sh
```

Check status:

```bash
squeue
```

!!! warning "Walltime default"
    If you do not set `--time`, the default is **8 hours**. The maximum is 7 days.
    Jobs that exceed their walltime will be terminated by the scheduler.

!!! note "Memory requests"
    `--mem` is total memory for the job. A job that goes over it is killed and shows as `OUT_OF_MEMORY` in `sacct`.
    Avoid `--mem-per-cpu`: CPUs are allocated in pairs, so `--mem-per-cpu=2G` on a 1-CPU job reserves 4GB.

!!! tip "Direct output to scratch"
    Always write Slurm output to `/scratch/%u/` instead of your home directory. Large log files can fill your home directory unexpectedly.
    `%u` = your username, `%x` = job name, `%j` = job ID.

## Per-job scratch directory

Every Slurm job automatically gets a private temporary directory at `/scratch/$USER/job_$SLURM_JOB_ID`. It is created before the job starts and **deleted when the job ends**. Use it for throwaway intermediate files.

```bash
#!/bin/bash
#SBATCH --job-name=my_job
#SBATCH --output=/scratch/%u/job_%j.out

JOB_SCRATCH="/scratch/$USER/job_$SLURM_JOB_ID"

# Copy input data to fast per-job scratch
cp /data/shared/my_dataset.csv "$JOB_SCRATCH/"
cd "$JOB_SCRATCH"

# ... run your computation ...

# Copy results to persistent storage before the job ends
cp results.csv /scratch/$USER/my_project/
```

!!! warning
    Files left only in the per-job scratch directory are lost when the job finishes. Always copy final results to your persistent scratch or home directory.
