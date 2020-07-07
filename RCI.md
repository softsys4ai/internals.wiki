# Apply for an account
Fill the application form in the [link](https://sc.edu/about/offices_and_divisions/division_of_information_technology/rci/account_request/index.php) to request an account.

# Create an environment for experiments
The research computing center provides a mechanism for users to create their own experimental environments by loading modules that have been installed. You may ask the research computing center to install applications/tools for you, which are not available but needs to be installed systematically. Basic subcommands of the command **module** are listed below.

* `module avail # display all available modules`
* `module load/unload <modulefile> # load/unload a module`
* `module list # list current loaded module`
* `module --help`

If all new stuff you needs is some Python packages, then you can first load one anaconda module and create a Python virtual environment and install necessary Python packages in the virtual environment. Then when submitting a job in the virtual environment, these installed Python packages will be carried over. An example of loading anaconda and install Python packages is given below.

* `module load python3/anaconda/5.2.0`
* `conda create --name  <environemnt_name>`
* `conda activate <environment_name>`
* `pip install <A Python package>`

# CPU and GPU job scripts
An example of a CPU job script
```bash
#!/bin/sh
#SBATCH --job-name=test
#SBATCH -n 28          # This is the number of compute cores, a lower number will queue faster (28 cores per machine)
#SBATCH -N 1           # this is the number of compute nodes requested, usually 1 unless MPI job
#SBATCH --output job_%j.out
#SBATCH --error job_%j.err

# Load some necessary module
module load <modulename>

# run you experiment
yourExecutableScript.bash <argument1> ... <argumentN>
```

* The standard output of the job: job<JobID>.out
* The standard error of the job : job<JobID>.err

An example of a job script that requests a GPU resource
```bash
#!/usr/bin/bash
#SBATCH --job-name=GPUTest
#SBATCH -n 1
#SBATCH -N 1
#SBATCH --output job%j.out
#SBATCH --error job%j.err
#SBATCH -p gpu
#SBATCH --gres=gpu:2

module load cuda/9.2 # match Tensorflow 1.12

yourExecutableScript.bash <argument1> ... <argumentN>
```

## Specify a working partition
If you want to deploy your task to any specific node, say `jamshidi-lab`, use `#SBATCH -p jamshidi-lab`. So, a sample job script that will be deployed in `jamshidi-lab` partition should look like
```bash
#!/usr/bin/bash
#SBATCH --job-name=specify_working_node
#SBATCH -n 1
#SBATCH -N 1
#SBATCH --output job%j.out
#SBATCH --error job%j.err
#SBATCH -p jamshidi-lab

module load <pre-installed module>

yourExecutableScript.bash <argument1> ... <argumentN>
```

# Basic Slurm commands
* `sbatch job.bash # submit a job`
* `squeue -l -u <username> # list jobs under the user, <username>`
* `scancel <JobID> # cancel a job by its ID`
For more detailed information of the usage, please refer to [the introduction of Slurm usage (U of SC Research Computing Center)](https://usc-rc.com/using-slurm/) and [the summary of slurm commands (slurm website)](https://slurm.schedmd.com/pdfs/summary.pdf)

## Info
* https://usc-rc.com/connecting-to-rci-systems/
* https://usc-rc.github.io/