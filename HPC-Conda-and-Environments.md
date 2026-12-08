# HPC: Conda and Environments

Conda gives each project its own set of Python packages, so projects don't break each other. Environments are large (often several GB), so install Conda on the lab share and not in your home directory ([quota 25 GB](HPC-Storage-and-Workflow)).

## Install Miniconda
Replace `{ONID}` with your username. First create your folder on the lab share if it doesn't exist: `mkdir -p /nfs/guille/eecs_research/soundbendor/{ONID}`.

```
cd /nfs/guille/eecs_research/soundbendor/{ONID}
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda.sh
bash miniconda.sh -b -p /nfs/guille/eecs_research/soundbendor/{ONID}/miniconda
rm miniconda.sh
/nfs/guille/eecs_research/soundbendor/{ONID}/miniconda/bin/conda init bash
```

Open a new shell afterward. Run the install from a compute node ([interactive session](HPC-Slurm-Basics)), not a submit node.

## Everyday commands
| Command | What it does |
|---|---|
| `conda create -n my-env python=3.10` | Make an environment |
| `conda activate my-env` | Use it |
| `conda install {package}` | Add a package (or `pip install {package}` inside the environment) |
| `conda env list` | List your environments |
| `conda deactivate` | Leave it |

For PyTorch, take the current install command from [pytorch.org](https://pytorch.org/get-started/locally/) and choose the CUDA version that matches the node.

## Use it in a batch job
```
source /nfs/guille/eecs_research/soundbendor/{ONID}/miniconda/bin/activate
conda activate my-env
```

## Move an environment between your laptop and the HPC
Keep an `environment.yml` in your project's Git repository:

```
conda env export --from-history > environment.yml     # on the machine where it works
conda env create -n my-env --file environment.yml     # on the other machine, with no environment active
```

Even if you run everything on the HPC, keep a matching local environment for your editor's linting and type checking.

## CUDA, compilers, and other cluster software
The cluster provides CUDA, GCC, CMake, MPI, and more through Lmod modules. You mostly don't need them for PyTorch from Conda, which brings its own CUDA runtime, but you do if you compile GPU code:

```
module avail cuda          # see versions
module load cuda/12.2      # use one (pick a version from the list)
module list                # what is loaded
module purge               # unload everything
```

Put `module load` lines in your batch script before the code that needs them, and load the same versions you built with. Details in OSU's [Lmod how-to](https://it.engineering.oregonstate.edu/hpc/lmod-howto) and [optimizing your HPC environment](https://it.engineering.oregonstate.edu/hpc/optimize).

## Check the GPU
In a session or job on a GPU node, `nvidia-smi` shows the GPUs you were given and their memory use. In Python, `torch.cuda.is_available()` should print `True`. If it prints `False`, you are on a node without a GPU or you did not ask for one (`--gres=gpu:1`).

## Faster alternative: Mamba
[Mamba](https://mamba.readthedocs.io/en/latest/) uses the same packages as Conda but solves dependencies much faster. It is fine to use once you are comfortable with Conda. Replace `conda` with `mamba` in the commands above.

## Python build tools
See [[Python Build Tools|Python-Build-Tools]] for `pip`, `venv`, and project setup.
