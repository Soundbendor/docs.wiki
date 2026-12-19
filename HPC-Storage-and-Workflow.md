# HPC: Storage and Workflow

## Where files go
| Place | Size | Use it for |
|---|---|---|
| `/nfs/stak/users/{ONID}` (home) | 25 GB quota | Dotfiles, small scripts, your SSH keys. Nothing big. |
| `/nfs/guille/eecs_research/soundbendor/{ONID}` | lab share (shared with the lab) | Your code, Conda, environments, results, large files that matter. Make this folder yourself. |
| `/nfs/hpc/share/{ONID}` (HPC scratch) | 1 TB quota, temporary | Run jobs here and keep temporary output here. Visible only on the cluster, **not backed up**, files over 90 days old may be purged, and deleted files can't be recovered. Never the only copy of anything. |
| `/scratch` (node-local) | node-dependent | Fast temporary space inside a job. Only that node sees it, and files can disappear without warning. Copy results out before the job ends. |

Home is shared across all engineering servers (`flip`, `submit`, `cn-m-1`, and so on). Anything you put there shows up everywhere. Check your usage with `quota -s` or `du -sh ~`. OSU's [optimizing your HPC environment](https://it.engineering.oregonstate.edu/hpc/optimize) page describes each storage option and its limits.

Keep anything you can't recreate in Git, on the lab share, or on your own machine. The HPC is not an archive.

## Shared lab resources
- **Datasets:** `/nfs/guille/eecs_research/soundbendor/datasets/<category>/<name>/`. Read-only originals. Copy what you need to your folder, and don't write into `datasets/`. To add or request one, use [sb-request](Requesting-Papers-Datasets-and-Models). The [dataset list](https://github.com/Soundbendor/docs/blob/main/inventory/datasets.md) shows what's there.
- **Models:** `/nfs/guille/eecs_research/soundbendor/models/`. See the [model list](https://github.com/Soundbendor/docs/blob/main/inventory/models.md). Set `HF_HOME=/nfs/guille/eecs_research/soundbendor/models/hf` and `TORCH_HOME=/nfs/guille/eecs_research/soundbendor/models/torch` so downloads are shared and not duplicated in your folder.
- **Papers:** `/nfs/guille/eecs_research/soundbendor/library/`, requested through sb-request.
- **Tools:** `/nfs/guille/eecs_research/soundbendor/tools/`. Programs and soundfonts installed once for the lab, such as FluidSynth. Point your project at the installed path instead of copying it. See the [tool list](https://github.com/Soundbendor/docs/blob/main/inventory/tools.md).

## Sharing files with the lab (group permissions)
Every lab member is in the Unix group `soundbendor`. Folders on the lab share are set so new files in them belong to that group. Whether your lab-mates can then open or edit your files depends on your **umask**, the default permission mask for files you create.

1. Check that you're in the group: `id` should list `soundbendor`.
2. Set a group-friendly umask. Add this line to `~/.bashrc` and open a new shell:
   ```
   umask 007
   ```
   New files are then readable and writable by you and the group, and closed to everyone else. Use `umask 027` instead if you want the group to read but not change your files.
3. **Batch jobs don't read `~/.bashrc`**, so also put `umask 007` near the top of your `sbatch` scripts. Otherwise files your jobs write may be closed to the group.
4. Fix files that already exist:
   ```
   chgrp -R soundbendor /nfs/guille/eecs_research/soundbendor/{ONID}/my-project
   chmod -R g+rwX /nfs/guille/eecs_research/soundbendor/{ONID}/my-project
   ```
   The capital `X` adds execute only to folders and files that already run, which is what you want.
5. Check the result with `ls -l`: the group column should read `soundbendor` and the permissions should look like `-rw-rw----` for files.

**Gotchas when moving or copying files into the lab share.** The group only applies to files created inside the lab share, and some commands carry the old group along:
- `mv` keeps the file's old group and mode when it stays on the same filesystem, so a file moved in from your home folder keeps your personal group. Run `chgrp -R soundbendor` and `chmod -R g+rwX` on it afterward.
- `rsync -a`, `tar -x` (as a normal user it keeps the stored modes) and `cp -p` copy the source's group and mode too. Use plain `cp -r`, or `rsync -rlt --no-g --no-p`, so the new files take the folder's group and your umask.
- Group `soundbendor` only means something inside the lab share. Files in your home folder or on scratch are not shared with the lab by it.

For private work, use `chmod -R go-rwx folder`. Shared datasets, models, tools, and the library are read-only for the group on purpose, so don't try to change their permissions. Request changes through sb-request.

## See what is using space
```
du -sh * | sort -h          # run inside a compute-node session, not on a submit node
```
[`dust`](https://github.com/bootandy/dust) gives a nicer view. Install with `cargo install du-dust` after installing Rust (`curl https://sh.rustup.rs -sSf | sh`). Run it in an `srun` session, because it is too heavy for submit nodes.

## How to develop
- **Edit locally, run on the HPC.** Keep every project in Git. Push from your laptop, pull on the HPC, and rebuild the environment from `environment.yml`. This is the most flexible option.
- **Edit on the HPC in a terminal editor** such as vim, emacs, or nano. Good if you already know one.
- **Keep sessions alive with `tmux`** on a submit node if you need a terminal that survives disconnects. Use it for editing and watching logs, not for long `srun` work (see [Slurm Basics](HPC-Slurm-Basics)).
- **VS Code Remote-SSH is not recommended.** The server it starts on the HPC is unreliable and tends to leave stray processes in your account. If you must, point it at a submit node and kill stragglers through [TEACH](https://teach.engr.oregonstate.edu/teach.php?type=want_auth) when needed.
- **Moving files:** `scp`, `rsync -avP`, or [Open OnDemand](https://ondemand.hpc.engr.oregonstate.edu). Use `rsync` for big folders, because it resumes after a break.
