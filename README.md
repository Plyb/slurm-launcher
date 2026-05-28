# slurm-launcher

Tiny helper for the pattern *"run this script locally, but if I'm on a Slurm login node, re-submit it as a batch job and exit."*


## Install

```bash
uv add git+https://github.com/Plyb/slurm-launcher
# or
pip install git+https://github.com/Plyb/slurm-launcher
```

## Usage

```python
import sys
from slurm_launcher import SlurmConfig, is_login_node, submit_slurm_job


def _prefetch() -> None:
    # Login-node-only work: downloads, cache warming, etc.
    ...


def _run() -> None:
    # The actual job — runs on the compute node.
    # heavy imports done in here
    ...


def main() -> None:
    if "--prefetch" in sys.argv and is_login_node():
        _prefetch()

    slurm = SlurmConfig(
        job_type="compute",
        time="01:00:00",
        gpus_per_node="h100:1",
        mem_per_cpu="128G",
        qos="cs",
        nodes=1,
        ntasks_per_node=1,
    )
    submit_slurm_job(slurm)
    _run()  # only reached on the compute node — login node exits via sys.exit


if __name__ == "__main__":
    main()
```

What happens:

- **On a login node** with `job_type="compute"` — `submit_slurm_job` renders an `sbatch` script that re-invokes the same script (with the same argv) under `srun`, submits it, prints the job id, and calls `sys.exit(0)`.
- **On a compute node** (or with `job_type="local"`) — `submit_slurm_job` returns immediately and `_run()` executes inline.

"Login node" is detected by `"login" in socket.gethostname()`.
