# Software management overview

Winston is configured for **user-managed software installations**.
You do not need administrator privileges (`sudo`) to install your own tools.

Two supported approaches:

- **Spack**: compiled system software (R, compilers, MPI, scientific libraries)
- **Miniconda**: user-level environments (Python/R packages, data science stacks)

Rule of thumb:
- Use **Spack** for system-level or compiled dependencies.
- Use **Conda** for Python/R packages and analysis workflows.
- It’s fine to mix them (see **Using envs in Slurm**).

## System overview

| Layer | Tool | Purpose |
|---|---|---|
| Shared base layer | Spack (`/opt/spack`) | Core system software (R, compilers, MPI, libraries) |
| User build area | `/data/spack/users/$USER` | Your Spack-built software install tree (on the scratch drive) |
| User environments | Miniconda (`~/miniconda3`) | Python/R environments + packages |
| Scheduler | Slurm | Runs jobs |
