# Slurm overview

Winston uses **Slurm** to queue jobs and allocate compute resources fairly.

You can use Winston in two main ways:

1. **Batch jobs (preferred):** submit a script; Slurm runs it when resources are available.
2. **Interactive jobs:** reserve resources, then work in a live shell.

!!! warning "Do not run heavy work in your login session"
    Winston is a single machine, so you log in to the same server that runs everyone's jobs.
    Small tests are fine, but intensive workloads must run via Slurm.
    Outside Slurm, each user is limited to **2 CPUs and 4GB RAM** in total.

## Quick commands

```bash
squeue               # view all jobs
squeue -u $USER      # view your jobs
scancel <JOBID>      # cancel a job
sinfo               # view partitions / nodes
winfo               # view allocated resources / cluster usage (local helper)
```

## Partitions

- `winston` (default): CPU jobs.
- `winston-gpu`: GPU jobs. Any job that requests a GPU is sent here automatically.

See **Reference → Cluster resources** for the limits on each.

## Priority

When jobs are waiting, Slurm ranks them using:

- **Role:** faculty jobs generally rank above postdoc and PhD jobs.
- **Recent usage:** the more you have used Winston recently, the lower your jobs rank. Past usage counts for half as much every 3 days.
- **Waiting time:** jobs gain a little priority as they wait, for up to 2 days.

Short jobs can also start early by filling gaps that larger jobs cannot use, so set a realistic `--time`.

To see why a job is waiting, check the `NODELIST(REASON)` column of `squeue -u $USER`:

| Reason | Meaning |
|---|---|
| `Priority` | Other jobs are ahead of yours |
| `Resources` | Waiting for CPUs, memory or a GPU to free up |
| `QOSGrpMemLimit`, `QOSGrpCpuLimit` | The partition is at its combined memory or CPU limit |
| `QOSMaxJobsPerUserLimit` | You already have the maximum number of jobs running |
