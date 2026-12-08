# HPC: Getting Started

## Get access
1. You need an engineering account. If you don't have one, register at [TEACH](https://teach.engr.oregonstate.edu) ([how to create one](https://it.engineering.oregonstate.edu/get-engr-account)).
2. In TEACH, open Account Tools, then High Performance Computing (HPC), and click Create if HPC is not enabled. It is usually ready by the next business day. See the [HPC FAQs](https://it.engineering.oregonstate.edu/hpc/faqs) if it isn't.
3. Attend an HPC intro session (required by OSU). See [Resources](HPC-Troubleshooting#where-to-get-help).
4. Ask Patrick to add you to the lab group so you can use the `soundbendor` partition and the lab share.

## Log in
The cluster has three submit nodes. You log in to one of them, and from there you start interactive sessions and send jobs to compute nodes:
- `submit-a.hpc.engr.oregonstate.edu`
- `submit-b.hpc.engr.oregonstate.edu`
- `submit-c.hpc.engr.oregonstate.edu`

```
ssh {ONID}@submit-b.hpc.engr.oregonstate.edu
```

Your ONID is your OSU username (for beerya@oregonstate.edu it is `beerya`). This works on campus (wired or `eduroam`). From home, see [Connecting from off campus](#connecting-from-off-campus) below.

Do not run heavy work on a submit node. They are shared by everyone and are for editing, `git`, `sbatch`, and `squeue`. Heavy processes are killed. Everything else goes to a compute node ([Slurm Basics](HPC-Slurm-Basics)). You can't `ssh` straight to a compute node either: reserve it with Slurm first (see the [FAQs](https://it.engineering.oregonstate.edu/hpc/faqs)).

## SSH keys
Without a key you enter your password and a Duo prompt on every connection. A key removes that.

1. Create a key (macOS, Linux, or Windows 10 and later): `ssh-keygen -t ed25519`. Accept the default location. A passphrase is optional.
2. Copy the public key to the engineering servers. The filespace is shared, so one server is enough:
   ```
   ssh-copy-id -i ~/.ssh/id_ed25519.pub {ONID}@access.engr.oregonstate.edu
   ```
3. Test it: `ssh {ONID}@access.engr.oregonstate.edu` should connect with no password or Duo prompt. Submit nodes then work the same way.

On Windows there is no `ssh-copy-id`. Use [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install), or do it by hand: print the key with `cat ~/.ssh/id_ed25519.pub`, log in to `access`, paste it as a new line in `~/.ssh/authorized_keys`, save, and test. GitHub's [SSH key guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) covers the same steps.

## Connecting from off campus
The HPC is only reachable from OSU's network. Off campus you have two options. We recommend ProxyJump.

### Option 1: SSH ProxyJump (recommended)
The EECS `access` server is reachable from anywhere. You connect to it first, then hop to a submit node:

```
ssh -J {ONID}@access.engr.oregonstate.edu {ONID}@submit-b.hpc.engr.oregonstate.edu
```

Set up the SSH keys above first so the hop doesn't prompt twice. To type `ssh hpc` instead, put this in `~/.ssh/config`:

```
Host access
    Hostname access.engr.oregonstate.edu
    User {ONID}

Host hpc
    Hostname submit-b.hpc.engr.oregonstate.edu
    User {ONID}
    ProxyJump access
```

### Option 2: OSU VPN
Install the OSU VPN client ([OSU guide](https://oregonstate.teamdynamix.com/TDClient/1935/Portal/KB/ArticleDet?ID=51154)) and connect. It works, but we advise against it. The VPN interferes with local web servers, with devices on your home network, and with some package repositories, and it adds load on your computer.

## A browser option: Open OnDemand
OSU also runs a web portal for the cluster at [ondemand.hpc.engr.oregonstate.edu](https://ondemand.hpc.engr.oregonstate.edu) (campus network or VPN). It gives you a file browser, a shell, and some interactive apps. It's handy for quick file transfers, but batch jobs are still the way to run real work.
