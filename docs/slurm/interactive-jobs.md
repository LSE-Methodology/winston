# Interactive jobs

Interactive jobs let you reserve resources and work “live” in a shell.

## Start an interactive shell

```bash
srun --mem=10G --cpus-per-task=4 --time=01:00:00 --pty bash
```

When the job starts, your prompt is inside it, and everything you run uses the resources you asked for. Type `exit` to finish and release them.

For a GPU, add `--gres=gpu:1`.

## Reserve resources first

`salloc` reserves resources that you can then use for several commands:

```bash
salloc --mem=10G --cpus-per-task=4 --time=01:00:00
```

!!! warning "Use `srun` inside `salloc`"
    After `salloc`, your shell is still your login session, with its limit of 2 CPUs and 4GB RAM.
    Put `srun --ntasks=1` in front of a command to run it on the resources you reserved:

    ```bash
    srun --ntasks=1 python my_script.py
    srun --ntasks=1 --pty bash    # or open a shell there
    ```

Type `exit` to release the reservation.

## Surviving disconnects

If your connection drops, an interactive job ends with it. To avoid this, start the job from inside `tmux`. It is not installed on Winston, but you can add it to a Conda environment:

```bash
conda install -c conda-forge tmux
```

For anything long, use a batch job instead.
