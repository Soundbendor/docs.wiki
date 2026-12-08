# HPC: Troubleshooting and Tips

## Key commands
| I want to... | Command |
|---|---|
| Log in | `ssh {ONID}@submit-b.hpc.engr.oregonstate.edu` |
| Get a terminal on a compute node | `srun -p soundbendor -A soundbendor -c 4 --mem=16G --gres=gpu:1 -t 02:00:00 --pty bash` |
| Submit a job | `sbatch job.sbatch` |
| See my jobs | `squeue -u {ONID}` |
| See what is running on the lab nodes | `squeue -p soundbendor` |
| See free CPUs and GPUs | `nodestat soundbendor` (or `nodestat dgx2`) |
| Cancel a job | `scancel {JOBID}` (all mine: `scancel -u {ONID}`) |
| Check how a finished job did | `seff {JOBID}` and `sacct -j {JOBID}` |
| Watch a log | `tail -f logs/my-job_{JOBID}.out` |
| Check my GPU | `nvidia-smi` (inside a GPU session or job) |
| Check disk use | `quota -s` (home) and `du -sh * \| sort -h` (a folder) |
| List and load software | `module avail`, `module load cuda`, `module list` |
| See my groups | `id` |

## Habits that prevent most problems
1. **Always pass `-A`** (account) and `-p` (partition). Match them: [table in Slurm Basics](HPC-Slurm-Basics).
2. **Work on compute nodes, not submit nodes.** Submit nodes are shared by everyone and kill heavy processes.
3. **Use `sbatch` for anything long.** Interactive sessions end when your connection drops.
4. **Ask for what you need and no more**, and set a real `-t`. Smaller requests start sooner and leave room for others.
5. **Write the script to a file.** Use a script file for `sbatch`. Don't use `sbatch --wrap`.
6. **Log to files** (`-o`, `-e`) and read the log first when a job fails.
7. **Checkpoint.** Save progress so a time-out or crash does not cost days.
8. **Keep big files off home.** Use the lab share ([Storage](HPC-Storage-and-Workflow)) and keep a copy of anything important off the HPC.
9. **Set `umask 007`** so lab-mates can use files you create ([group permissions](HPC-Storage-and-Workflow#sharing-files-with-the-lab-group-permissions)).
10. **Put environment setup in the script.** Batch jobs don't read `~/.bashrc`: activate Conda and load modules inside the job script.
11. **Keep projects in Git** and pin your dependencies in `environment.yml`.
12. **Cancel what you aren't using** (`scancel`), and don't hold a GPU session open while you're away.

## Common problems
| What you see | Likely cause | Fix |
|---|---|---|
| `sbatch: command not found` | Not on a submit node, or the Slurm module isn't loaded | Log in to `submit-a/b/c`, then run `module load slurm` |
| `Invalid account or account/partition combination` | Missing or wrong `-A` | `soundbendor` for the `soundbendor` partition, `eecs` for `share`, `dgx2`, `dgxh` |
| Job stays `PD` (pending) | Resources busy, or lower priority than others | `squeue -u {ONID}` shows the reason. Wait, request less, or try `share` |
| `Access denied by pam_slurm_adopt` when you `ssh` to a node | You hold no job on that node | Reserve it with Slurm first ([OSU FAQ](https://it.engineering.oregonstate.edu/hpc/faqs)) |
| `conda: command not found` in a job | Job did not read `.bashrc` | Add `source .../miniconda/bin/activate` to the script |
| `CUDA out of memory` | Model or batch too big for the GPU | Smaller batch, mixed precision, or a node with larger GPUs ([Slurm Basics](HPC-Slurm-Basics)). `nvidia-smi` shows what is in use |
| `torch.cuda.is_available()` is `False` | No GPU requested, or a CPU-only PyTorch build | Add `--gres=gpu:1`. Reinstall PyTorch with a CUDA build |
| Job killed with `OUT_OF_MEMORY` or `oom-kill` | Asked for too little RAM | Check `seff {JOBID}`, raise `--mem` |
| Job ended with `TIMEOUT` | Reached `-t` | Raise `-t`, and checkpoint so it can resume |
| `Disk quota exceeded` | Home is full (25 GB) | Find large folders with `du -sh ~/* ~/.[a-z]* \| sort -h`. Move caches and environments to the lab share |
| `Permission denied` on a lab file | The file or folder is not group-readable | Ask its owner to run the `chgrp`/`chmod` commands in [Storage](HPC-Storage-and-Workflow). Don't change shared datasets |
| `Permission denied` writing in `datasets/`, `models/`, or `library/` | Those are read-only for the group | Request changes with [sb-request](Requesting-Papers-Datasets-and-Models) |
| Your terminal freezes or is slow | Busy submit node | Try another of `submit-a/b/c` and keep heavy work on compute nodes |
| `tmux` or `srun` session killed | It used too much CPU or memory on the submit node | Move the work into an `sbatch` job ([OSU FAQ](https://it.engineering.oregonstate.edu/hpc/faqs)) |
| Many stray processes after VS Code Remote-SSH | Its server isn't cleaned up | Kill your processes from [TEACH](https://teach.engr.oregonstate.edu/teach.php?type=want_auth), and avoid Remote-SSH |
| Files missing from `/nfs/hpc/share` | 90-day purge | Scratch is temporary. Keep originals on the lab share or in Git |

## Where to get help
- **Check first:** OSU's [HPC FAQs](https://it.engineering.oregonstate.edu/hpc/faqs) and [cluster status and news](https://it.engineering.oregonstate.edu/hpc/hpc-cluster-status-and-news) for outages and maintenance.
- **OSU support:** open a ticket through the College of Engineering IT help page and put "COE HPC" in the subject line so it gets routed to the HPC team ([FAQ](https://it.engineering.oregonstate.edu/hpc/faqs)).
- **The lab:** ask in the lab chat or ask Patrick. Say the job number, the script path, and the exact error text.
- **Training:** HPC manager Rob Yelle runs intro sessions, which OSU requires: [book one](https://outlook.office365.com/owa/calendar/HPCworkshop@OregonStateUniversity.onmicrosoft.com/bookings/s/U-N8PbNjJEKGOBurPBr_SQ2).

## References
- OSU HPC: [home](https://it.engineering.oregonstate.edu/hpc), [request access](https://it.engineering.oregonstate.edu/hpc/request-coe-hpc-access), [about the cluster](https://it.engineering.oregonstate.edu/hpc/about-cluster), [Slurm how-to](https://it.engineering.oregonstate.edu/hpc/slurm-howto), [Lmod how-to](https://it.engineering.oregonstate.edu/hpc/lmod-howto), [optimize your environment](https://it.engineering.oregonstate.edu/hpc/optimize), [projects](https://it.engineering.oregonstate.edu/hpc/projects)
- Slurm: [quickstart](https://slurm.schedmd.com/quickstart.html), [`sinfo`](https://slurm.schedmd.com/sinfo.html), [`srun`](https://slurm.schedmd.com/srun.html), [`sbatch`](https://slurm.schedmd.com/sbatch.html), [`squeue`](https://slurm.schedmd.com/squeue.html), [`sacct`](https://slurm.schedmd.com/sacct.html)
- Conda: [cheatsheet](https://docs.conda.io/projects/conda/en/latest/_downloads/843d9e0198f2a193a3484886fa28163c/conda-cheatsheet.pdf), [managing environments](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html), [Mamba](https://mamba.readthedocs.io/en/latest/)
