# Python 2 setup

## NCI

This section describes setup on the Australian [National Computational Infrastructure (NCI)](https://nci.org.au) facilities. NCI has two primary high end computational resource platforms - [Raijin](https://nci.org.au/systems-services/peak-system/raijin/) for batch HPC computation, and [VDI](https://nci.org.au/services/vdi/) for interactive development and analysis. Below are documented the setup steps for Python 2 on each of these platforms.

On both VDI and Raijin, a Python 2.7.11 compatible environment has been established. Note that on both systems the system default is *Python 2.6*, which will not be usable with `hiperseis`, so it is essential the user `module load` a Python 2.7 module -- see instructions below.

### VDI

**Initial setup of Python 2 virtual environment:**

Start from a freshly opened terminal window on VDI.

1. In home directory, `mkdir venv` if this folder does not yet exist.
2. `module purge`
3. `module load python/2.7.11 virtualenv/15.0.2-py2.7`
4. `python -m virtualenv venv/py2.7.11`
5. Create a new file in your VDI home directory named `py2_vdi_setup.sh` and paste the following into it:
```
module purge
module load git/2.9.5
module load gcc/4.9.0
module load python/2.7.11
module load virtualenv/py2.7
module load cython/0.24-py2.7
module load mpi4py/2.0.0-ompi-1.8.4-py2.7
module load libspatialindex/1.8.5
module list
export PROJ_DIR=/g/data/ha3/am7399/local
export PATH=$PROJ_DIR/bin:$PATH
source ~/venv/py2.7.11/bin/activate
```
6. Log out of VDI terminal and log in again.
7. Each time you log in, run `source ~/py2_vdi_setup.sh` to activate your Python 2 virtual environment.

For remainder of setup, follow instructions under **Installation of libraries to Python 2 virtual environment** below.

### Raijin

**Initial setup of Python 2 virtual environment:**

Start from a fresh login on raijin.nci.org.au

1. In home directory, `mkdir venv` if this folder does not yet exist.
2. `module purge`
3. `module load python/2.7.11`
4. `pip install --user virtualenv`
5. `python -m virtualenv venv/py2.7.11`
6. Create a new file in your Raijin home directory named `py2_raijin_setup.sh` and paste the following into it:
```
module purge
module load git/2.9.5
module load gcc/4.9.0
module load python/2.7.11
module load mpi4py/2.0.0
module list
export PROJ_DIR=/g/data/ha3/am7399/local
export PATH=$PROJ_DIR/bin:$PATH
source ~/venv/py2.7.11/bin/activate
```
7. Log out of raijin and log in again.
8. Each time you log in, run `source ~/py2_raijin_setup.sh` to activate your Python 2 virtual environment.


**Installation of libraries to Python 2 virtual environment:**

TBD
