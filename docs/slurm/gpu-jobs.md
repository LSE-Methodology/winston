# GPU jobs

Use the GPU partition for CUDA workloads.

## Partitions

- `winston` (default): general CPU queue (use for most jobs)
- `winston-gpu`: GPU jobs only

Every GPU job must request a GPU with `--gres=gpu:1`. Jobs that do are sent to `winston-gpu` automatically, and CPU-only jobs submitted to `winston-gpu` are rejected.

!!! note "GPU partition limits"
    Running GPU jobs share up to **96 CPUs** and **122GB RAM** between them.
    If you do not specify otherwise, a job gets **6 CPUs** and **8GB RAM** per GPU. This is system memory, separate from the 48GB on each GPU.

!!! tip "Set memory with `--mem`"
    8GB is often too little for loading large models. Request what you need with `--mem`, as below, rather than `--mem-per-gpu`.

!!! tip "Share the GPUs"
    Winston has only two GPUs. Please release them when you are not using them, and avoid holding one in an idle interactive session.

## Example: GPU batch job

Create a batch script `my_gpu_job.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=my_gpu_job
#SBATCH --partition=winston-gpu
#SBATCH --gres=gpu:1
#SBATCH --time=02:00:00
#SBATCH --mem=20G
#SBATCH --cpus-per-task=4
#SBATCH --output=/scratch/%u/%x_%j.out
#SBATCH --error=/scratch/%u/%x_%j.err

source ~/miniconda3/etc/profile.d/conda.sh
conda activate py311

python train.py
```

Submit with:

```bash
sbatch my_gpu_job.sh
```

!!! tip
    Once running, use `scontrol show job <JOBID>` to confirm your GPU allocation, and `nvidia-smi` to see how busy both GPUs are.
