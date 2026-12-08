# HPC: Slurm Basics

Slurm shares the cluster's compute nodes. You don't get a machine of your own. You ask Slurm for a node, some CPUs, memory, and GPUs for a length of time, and it starts your work when they are free. There are two ways to ask: an interactive session (this page) and a [batch job](HPC-Batch-Jobs).

## Our nodes
The lab owns two nodes, both in the `soundbendor` partition (account `soundbendor`):

| Node | CPUs | GPUs | RAM |
|---|---|---|---|
| `cn-m-1` | 8 | 6x NVIDIA Tesla T4 (15 GB each) | 192 GB |
| `cn-m-2` | 16 | 2x NVIDIA Quadro RTX 6000 (24 GB each) | 192 GB |

OSU research accounts can also use shared partitions:

| Partition | Account | What it is | Time limit |
|---|---|---|---|
| `soundbendor` | `soundbendor` | Our two nodes | none |
| `share` | `eecs` | Shared CPU and GPU nodes | 14 days |
| `dgx2` | `eecs` | NVIDIA DGX servers with V100 GPUs (limit 4 GPUs per user) | 7 days |
| `dgxh` | `eecs` | DGX servers with H100 GPUs | 2 days |

Course accounts may have their own limits. Always pass `-A`. A job without an account is rejected or lands on the wrong one.

Our nodes are shared by the whole lab. Keep requests modest, release sessions you're not using, and check who is running before you start (next section). OSU describes the full cluster on its [about the cluster](https://it.engineering.oregonstate.edu/hpc/about-cluster) page, and posts outages and maintenance on [cluster status and news](https://it.engineering.oregonstate.edu/hpc/hpc-cluster-status-and-news). OSU's own [Slurm how-to](https://it.engineering.oregonstate.edu/hpc/slurm-howto) covers the same ground from their side.

## Check what is free
- `squeue -p soundbendor` lists jobs on our nodes. Add `-u {ONID}` for yours only.
- `nodestat dgx2` shows how many CPUs, GPUs, and how much RAM are used on each node of a partition. Handy for picking the least busy DGX node.
- `sinfo -p soundbendor` shows node states. More in the [sinfo docs](https://slurm.schedmd.com/sinfo.html).

## Interactive sessions
An interactive session gives you a terminal on a compute node with a fixed share of its resources. Use it to test, debug, and run short work:

```
srun -p soundbendor -A soundbendor -w cn-m-2 -t 02:00:00 -c 4 --mem=16G --gres=gpu:1 --pty bash
```

- `-p` partition, `-A` account (table above). Both are required.
- `-w` the node (optional). Leave it off to let Slurm choose.
- `-t` how long the session lives (`D-HH:MM:SS`). When it ends, the session and anything running in it stop.
- `-c` CPUs. `--mem` RAM. `--gres=gpu:N` GPUs. Defaults are 1 CPU and no GPU.
- `--pty bash` gives you a shell.

Your session ends when your SSH connection drops, and `srun` sessions inside `tmux` die when the submit node ends your `tmux` for using too much CPU or memory ([OSU FAQ](https://it.engineering.oregonstate.edu/hpc/faqs)). For anything that runs longer than a sit-down session, use a [batch job](HPC-Batch-Jobs) instead.

### Need a shell on a node while a job runs?
Submit a batch job (even one that just runs `sleep 3600`), then `ssh` to the node it lands on. Slurm only lets you `ssh` to a node where you hold a running job. More options in the [srun docs](https://slurm.schedmd.com/srun.html).
