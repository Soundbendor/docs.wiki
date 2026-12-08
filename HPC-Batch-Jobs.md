# HPC: Batch Jobs

A batch job runs in the background. You write a shell script that says what resources you need and what to run, and submit it with `sbatch`. It keeps running after you log out, and you can queue many at once. Use batch jobs for training, extraction, and anything longer than a short test.

## An example script
Save as `train.sbatch`. The script must be a file (do not use `sbatch --wrap`).

```
#!/bin/bash
#SBATCH -p soundbendor
#SBATCH -A soundbendor
#SBATCH -w cn-m-2
#SBATCH --job-name=my-training
#SBATCH -t 1-00:00:00
#SBATCH -c 4
#SBATCH --mem=40G
#SBATCH --gres=gpu:1
#SBATCH -o logs/%x_%j.out
#SBATCH -e logs/%x_%j.err

source /nfs/guille/eecs_research/soundbendor/{ONID}/miniconda/bin/activate
conda activate my-env
python3 train.py --epochs 50
```

- The `#SBATCH` lines use the same options as `srun` ([Slurm Basics](HPC-Slurm-Basics)). `-A` is required.
- `-o` and `-e` send the output and errors to files. `%x` is the job name and `%j` the job number. Create the `logs/` folder first. If you leave them out, the log goes to `slurm-<jobid>.out` in the folder you submitted from.
- Batch jobs do not read your `.bashrc`. That is why the script activates Conda itself ([Conda and Environments](HPC-Conda-and-Environments)).

## Submit and manage
```
sbatch train.sbatch          # prints "Submitted batch job 12345"
squeue -u {ONID}             # your jobs and their state (PD = waiting, R = running)
scancel 12345                # cancel a job
seff 12345                   # CPU and memory efficiency after it finishes
sacct -j 12345 --format=JobID,State,Elapsed,MaxRSS    # what happened afterward
scontrol show job 12345      # full details of a queued or running job
tail -f logs/my-training_12345.out                    # watch the log
```

If a job stays `PD`, `squeue` shows the reason (for example `Resources` or `Priority`). It means the resources are in use or someone is ahead of you.

## Job arrays and dependencies
- Run the same script many times with different inputs: `#SBATCH --array=0-9`, and read `$SLURM_ARRAY_TASK_ID` in the script. Add `%3` (`--array=0-9%3`) to run at most three at a time.
- Run job B after job A succeeds: `sbatch --dependency=afterok:12345 b.sbatch`.

## Good habits
- Ask for only what you need. Large requests wait longer and block other people.
- Set a realistic `-t`. A job is killed at its time limit, so save checkpoints.
- Write checkpoints and resume from them, so a time-out costs minutes and not days.
- Test the script with a short run first.
- For work over a few hours or with several GPUs, use `share` or `dgx2` (account `eecs`) so you don't tie up our two nodes.

Jobs submitted with `sbatch` keep running if your network, VPN, or `tmux` session drops, which is why OSU recommends them over long `srun` sessions ([FAQ](https://it.engineering.oregonstate.edu/hpc/faqs)). More options: OSU's [Slurm how-to](https://it.engineering.oregonstate.edu/hpc/slurm-howto) and the [sbatch docs](https://slurm.schedmd.com/sbatch.html).
