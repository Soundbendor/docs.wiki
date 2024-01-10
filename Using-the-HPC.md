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

7: Disconnect from your SSH connection and verify that new connections don't require a password or Duo authorization. 


## Connecting Outside of Campus

### Option 1: VPN

### Option 2: ProxyJump

# Resources
- HPC Manager Rob Yelle hosts frequent [Intro to HPC training sessions](https://outlook.office365.com/owa/calendar/HPCworkshop@OregonStateUniversity.onmicrosoft.com/bookings/s/U-N8PbNjJEKGOBurPBr_SQ2), which are mandatory.
- An explanation of Slurm: https://slurm.schedmd.com/quickstart.html
- OSU's HPC Onboarding: https://it.engineering.oregonstate.edu/hpc
- OSU's Slurm how-to: https://it.engineering.oregonstate.edu/hpc/slurm-howto
- Hardware available on the HPC: https://it.engineering.oregonstate.edu/hpc/about-cluster
- Github guide to SSH keys: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent


