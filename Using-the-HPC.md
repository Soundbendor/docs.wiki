# Intro to HPC

[OSU's High Performance Compute Cluster (HPC)](https://it.engineering.oregonstate.edu/hpc) is a large compute server maintained by the College of Engineering. Our cluster maintains many nodes for CPU and GPU-intensive workflows, with partitions specifically optimized for deep learning workflows, such as Nvidia's `dgx2` servers. 

## Requesting Account Access
In order to use OSU's High-Performance Compute Cluster (HPC), you first need the appropriate permissions added to your engineering account. 

If you do not yet have an engineering account with OSU, please register for one: https://teach.engr.oregonstate.edu. 

A tutorial for creating TEACH accounts can be found here: https://it.engineering.oregonstate.edu/get-engr-account

After creating an engineering account, you will need to enable HPC access. From TEACH, under Account Tools, select High Performance Computing (HPC). If your HPC account is not already enabled, click Create to add HPC permissions to your account.  

# Logging in

The HPC is configured with three `submit` nodes, which allow HPC users to run interactive sessions and dispatch jobs to one or more compute nodes without directly connecting to each specific node. To access HPC resources, first you will need to create an SSH connection to one of these `submit` nodes. You will connect to one of the following hosts:
- `submit-a.hpc.engr.oregonstate.edu`
- `submit-b.hpc.engr.oregonstate.edu`
- `submit-c.hpc.engr.oregonstate.edu`

To connect to one of these nodes, simply run `ssh {ONID}@submit-{a, b, c}.hpc.engr.oregonstate.edu`. where your ONID is the username assigned to your email (e.g. for Aidan Beery, email would be beerya@oregonstate.edu, ONID would be `beerya`). Note that this connection will only work if you are on campus and connected to OSU's network (either wired or via `eduroam`). If you are off-campus, see Connecting Outside of Campus. 

## Adding SSH Keys
On login, you will be prompted for your ONID password. This will be required for every SSH connection you make. which can be very tedious. To eliminate the need for password entry and streamline the logon process, you can set up SSH keys between your client and OSU's servers. These SSH keys will work for any server managed by the College of Engineering (`flip`, `pelican`, `babylon`, `submit`, `os1`, etc.)

To add SSH keys, you will first need to generate an SSH key (or use an existing one). We assume for this tutorial you have never created an SSH key before. To do so, on Windows 10 or later, macOS, or Linux, run `ssh-keygen -t ed25519`. We recommend saving the key in the default location, which will be `/home/{USERNAME}/.ssh/id_ed25519` for macOS and Linux users, and `c:\Users\{USERNAME}\.ssh\id_ed25519` for Windows users. A SSH key passphrase is optional, but can improve security for sensitive applications. 

After this, you will want to add your host's new SSH public key to the target server. For Linux and macOS, the process is relatively simple:

Use `ssh-copy-id -i ~/.ssh/id_ed25519.pub {ONID}@access.engr.oregonstate.edu`. The specific host we copy our SSH key to does not matter, as the engineering filespace is shared via `nfs` across all engineering-managed nodes. So, copying to `access` will enable passwordless login to `submit` and more. You will be prompted for your ONID password, as well as for Duo authentication. After this, test your new SSH key with `ssh {ONID}@access.engr.oregonstate.edu`. You should automatically connect to `access` without requiring a password or Duo prompt.

Windows does not ship with `ssh-copy-id` by default. It is as this point I would encourage the user to look into using [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install) for their development workflow. However, without using `ssh-copy-id` the following is the most straightforward way to copy an SSH key.
1. `cat ~/.ssh/id_ed25519.pub`
2. Take the resulting public key and copy it to your system clipboard
3. Connect to `access` with `ssh {ONID}@access.engr.oregonstate.edu`, providing password and Duo authorization
4. Open `~/.ssh/authorized_keys` in your prefered editor (e.g. `nano`, `vi`, `emacs`)
5. Paste your copied public key into the authorized keys file.
6. Save the file (`:x` for `vi`/vim) 
7. Disconnect from your SSH connection and verify that new connections don't require a password or Duo authorization. 


## Connecting Outside of Campus

For security reasons, OSU's HPC is only accessible from devices within OSU's network. However, if you are working from home or operating remotely, there are procedures to follow to connect your device to a publicly accessible gateway hosted on OSU's network first, and then connect to the HPC via this proxy. 

### Option 1: VPN

The most commonly supported way remotely connecting to OSU's subnet is to use the OSU VPN. Please see the following article for a step-by-step guide on installing the Cisco AnyConnect VPN client and authenticating your device with OSU's VPN server: https://oregonstate.teamdynamix.com/TDClient/1935/Portal/KB/ArticleDet?ID=51154 

### Option 2: ProxyJump

Though it is the most common method to route your device's traffic through OSU's network, **using the VPN is not the recommended method for connecting to the HPC remotely**. We strongly encourage lab members to set up a SSH ProxyJump in order to connect to the VPN, as the VPN can cause issues with:

- Local web development (when hosting a web server on your LAN) 
- Local embedded/on-device development (when connected to a device on your LAN)
- Third-party Linux package repositories (which can sometimes be blocked by OSU's firewall) 

As well as increase overall resource utilization on your device. OSU EECS maintains multiple servers with permissive firewalls, allowing students to connect to EECS compute resources without needing to be on OSU's subnet. In principle, we can connect our remote client to one of these access nodes, and then from that server, SSH to a restricted node inside OSU's network, such as the HPC `submit` nodes. To connect this way, use the following command:

```ssh -J {ONID}@access.engr.oregonstate.edu {ONID}@submit-[a, b, c].hpc.engr.oregonstate.edu```

The `-J` option for `ssh` "jumps" our connection to `submit` by using `access` as a proxy. Since `access` is accessible by devices not on OSU's subnet, we indirectly connect to the HPC without the use of a VPN.

To simplify SSH-based workflows, it is advised to set up a ssh config (`~/.ssh.config`). Here is an example ssh config entry for the HPC. 

```
Host flip
    Hostname flip.engr.oregonstate.edu
    User {ONID}
    LogLevel error
    Port 22 

Host hpc
    Hostname submit-u.hpc.engr.oregonstate.edu
    User {ONID}
    LogLevel error
    Port 22
```

After configuring your SSH config, you can connect to `submit-b` simply with `ssh hpc`

# Getting Started with Slurm

Slurm is a workload management and job scheduling system. It allows for compute resources to be shared by a variety of users. Instead of provisioning each user a virtual machine, Slurm uses a job queue system to allow users to dispatch a job to one or many compute nodes within the cluster, and execute that user's job once there is available capacity on the node(s). A user can interact with the HPC via Slurm with either an interactive session (running on a specified node) or by submitting a batch job to run in the background (functionally similar to a detached process). 

## Hardware Specifications. 

Our lab has exclusive ownership over two nodes on OSU's HPC - `cn-m-1` and `cn-m-2` 

cn-m-1

- CPU: 2x Intel Xeon Gold 5222, 4 cores @ 3.10 GHz
- GPU: 6x Nvidia Tesla T4, 15GB VRAM
- RAM: 192GB

cn-m-2

- CPU: 2x Intel Xeon Silver 4215, 8 cores @ 2.50 GHz
- GPU: 2x Nvidia Quadro RTX 6000, 24GB VRAM
- RAM: 192GB

In addition, OSU research students have access to the `dgx` nodes. Nvidia's DGX servers are nodes designed specifically with AI/ML workloads in mind, and feature very powerful GPU configurations with very large pools of VRAM for storing and computing large datasets or models. 

As of 01/29/2024, `submit` nodes, `cn-m-1`, and `cn-m-2` are running CentOS Linux 7.9. In the future, these will be upgraded to Rocky Linux 9 to match the current images deployed on `flip` and other student-facing OSU EECS compute resources. 

You can find more information on OSU's HPC performance capabilities here: [https://it.engineering.oregonstate.edu/hpc/about-cluster](https://it.engineering.oregonstate.edu/hpc/about-cluster)

## Checking Node Availability & Info

Before scheduling a job, it is often useful to know what the current status of your selected nodes so you can select nodes with lower utilization. 

To see what jobs are currently running on our lab's partition, use `squeue -p soundbendor`. `squeue` lists all active jobs in a given partition. A partition is a group of nodes in the cluster with specific properties or permissions. `soundbendor` is the partition consisting of the nodes `cn-m-1` and `cn-m-2`. Only members of Soundbendor Lab have access to these nodes. Other partitions include `dgx-2` and `dgxh`

![](https://imgur.com/a/RC3KjOQ)

## Starting an Interactive Session

## Submitting a Job with sbatch

# Configuring Your Development Environment

- Disk Space Management 
`/nfs/guille/eecs_research/soundbendor`

- Installing Miniconda to the Lab Space



# Troubleshooting
### Command Not Found: `slurm`
If you are unable to use the `slurm` binary, 

- Verify that you are connected to one of the `submit` nodes.
- Load the `slurm` module using `module load slurm`. 



# Resources
- HPC Manager Rob Yelle hosts frequent [Intro to HPC training sessions](https://outlook.office365.com/owa/calendar/HPCworkshop@OregonStateUniversity.onmicrosoft.com/bookings/s/U-N8PbNjJEKGOBurPBr_SQ2), which are mandatory.
- An explanation of Slurm: https://slurm.schedmd.com/quickstart.html
- OSU's HPC Onboarding: https://it.engineering.oregonstate.edu/hpc
- OSU's Slurm how-to: https://it.engineering.oregonstate.edu/hpc/slurm-howto
- Hardware available on the HPC: https://it.engineering.oregonstate.edu/hpc/about-cluster
- Github guide to SSH keys: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent


