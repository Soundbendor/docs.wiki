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

## Connecting Outside of Campus

### Option 1: VPN

### Option 2: ProxyJump

# Resources
- HPC Manager Rob Yelle hosts frequent [Intro to HPC training sessions](https://outlook.office365.com/owa/calendar/HPCworkshop@OregonStateUniversity.onmicrosoft.com/bookings/s/U-N8PbNjJEKGOBurPBr_SQ2), which are mandatory.
- An explanation of Slurm: https://slurm.schedmd.com/quickstart.html
- OSU's HPC Onboarding: https://it.engineering.oregonstate.edu/hpc
- OSU's Slurm how-to: https://it.engineering.oregonstate.edu/hpc/slurm-howto
- Hardware available on the HPC: https://it.engineering.oregonstate.edu/hpc/about-cluster


