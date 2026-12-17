# Cluster resources

## Compute

- 96 physical cores, which Slurm counts as **192 CPUs** (two hardware threads per core)
- ~250GB RAM
- 2 × RTX 6000 Ada Generation (48GB VRAM each)

### Partition limits

| | `winston` (default) | `winston-gpu` |
|---|---|---|
| Use for | CPU jobs | GPU jobs |
| CPUs, all running jobs combined | 180 | 96 |
| Memory, all running jobs combined | 179GB | 122GB |
| GPUs | None | At least 1 per job, 2 in total |
| Running jobs per user | 70 | No fixed limit |
| Default walltime | 8 hours | 8 hours |
| Maximum walltime | 7 days | 7 days |
| Default CPUs | 1 | 6 per GPU |
| Default memory | 1GB per CPU | 8GB per GPU |

The combined limits are shared by everyone. If a partition is at its limit, your job waits in the queue until other jobs finish, even if `winfo` shows free resources.

A single job cannot ask for more than its partition's combined limit. On `winston-gpu` such a job is rejected when you submit it; on `winston` it stays in the queue and never starts.

### CPUs and cores

Slurm allocates whole physical cores, so CPUs are handed out in pairs. A job that asks for 1 CPU is given 2.

### Checking availability

```bash
winfo
```

!!! note
    `winfo` is a local helper; you can also use `sinfo` and `squeue` for Slurm-wide views.

## Storage

Winston has two NVMe drives:

| Drive | Capacity | Mount | Purpose |
|---|---|---|---|
| Micron 2048GB | 1.9TB | `/` (root) | OS, home directories, `/data` (except `/data/spack`) |
| Samsung 1024GB | 954GB | `/scratch` | Working data, active job data, Spack builds (`/data/spack`) |

### Directory structure

```
/home/<username>/          Code, configs, environments (persistent)
/scratch/<username>/       Large files, active working data (persistent)
/scratch/<username>/job_N/ Auto-created per Slurm job, auto-deleted on completion
/data/shared/              Shared datasets (read/write for all hpc-users)
/data/projects/<name>/     Private or collaborative project directories
```

### Where to put what

| Location | Use for | Avoid |
|---|---|---|
| `/home/<username>/` | Source code, scripts, conda environments, configs, small files | Large datasets, model checkpoints, HuggingFace/Ollama caches |
| `/scratch/<username>/` | Large datasets, model outputs, cache directories (symlinked from `~/.cache`) | — |
| `/scratch/<username>/job_N/` | Throwaway intermediate files during a job | Anything you need after the job ends |
| `/data/shared/` | Datasets multiple users need | Personal files |
| `/data/projects/<name>/` | Persistent project data shared across collaborators | — |

### Storage quotas

Quotas are a **safety net** to prevent accidental disk-filling incidents, not a usage target.

**Root drive (`/`)** — includes `/home` and `/data`:

| Role | Hard cap |
|---|---|
| Faculty | 500GB |
| Postdocs | 500GB |
| PhD students | 500GB |

**Scratch drive (`/scratch`)**:

| Scope | Hard cap |
|---|---|
| Per user (including your Spack builds) | 400GB |

If you hit your hard cap you cannot write new files until you free space. Contact the admin if your cap needs adjusting.

Check your usage against your caps with `quota -s`.

### Home directory warnings

Usage warnings are displayed at login when your home directory exceeds **50GB**, **100GB**, or **200GB**.

### Scratch stale file notices

Files on `/scratch` untouched for **6+ months** will trigger a login reminder asking you to archive or remove them. Nothing is automatically deleted.

## Weekly resource report

Every Monday, Winston summarises your jobs that finished in the previous week. If you had any, you see a short version when you log in: how many jobs finished, how many ran out of memory, and whether any asked for far more CPU or memory than they used. It also gives the path to the full report, which other users cannot read.

Use it to adjust your `--mem` and `--cpus-per-task` requests. Smaller requests start sooner and leave room for others.

## Security

- Home directories are **private** (other users cannot read your files).
- Scratch directories are **private** (mode 700).
- Per-job scratch is **private** (mode 700, owned by the job submitter).
- `/data/shared/` is accessible to all `hpc-users` group members.
- `/data/projects/` directories have per-project access control.
