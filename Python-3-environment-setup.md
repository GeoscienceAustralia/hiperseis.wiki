# Python 3 setup

## Setup Python Virtual Environment

### Linux

Set up virtual Python 3 environment for use with HiPerSeis using the customary process. See [HiPerSeis in Ubuntu Linux ](https://github.com/GeoscienceAustralia/hiperseis/wiki/HiPerSeis-Installation-Guide-on-Ubuntu-18.04-Linux-System)

### Windows

Anaconda distribution is recommended. Set up virtual Python 3 environment for use with HiPerSeis according to Anaconda directions.

### NCI: VDI

This and the following section describes setup on the Australian [National Computational Infrastructure (NCI)](https://nci.org.au) facilities. NCI has two primary high end computational resource platforms - [Gadi](https://nci.org.au/our-systems/hpc-systems) for batch HPC computation, and [VDI](https://nci.org.au/our-services/data-services) for interactive development and analysis. Below are documented the setup steps for Python 3 on each of these platforms.

**Initial setup of Python 3 virtual environment:**

Start from a freshly opened terminal window on VDI.

1. In home directory, `mkdir venv` if this folder does not yet exist.
2. `module purge`
3. `module load python3/3.6.2`
4. `python3 -m venv venv/py3.6.2`
5. Create a new file in your VDI home directory named `py36_vdi_setup.sh` and paste the following into it:
```
module purge
module load git
module load gcc/4.9.0
module load python3/3.6.2
module load openmpi/1.8.8
module load libspatialindex/1.8.5
module load geos/3.5.0
module load proj/4.9.3
module list
source ~/venv/py3.6.2/bin/activate
```
6. Log out of VDI terminal

**Subsequent logins**

Each time you log in, run `source ~/py36_vdi_setup.sh` to activate your Python 3 virtual environment.

### NCI: Gadi

**Initial setup of Python 3 virtual environment:**

Start from a fresh login on gadi.nci.org.au

1. In home directory, `mkdir venv` if this folder does not yet exist.
2. `module purge`
3. `module load python3-as-python`
4. `python3 -m venv venv/py3.6`
5. Create a new file in your Gadi home directory named `py36_gadi_setup.sh` and paste the following into it:
 ```
export LC_ALL=en_AU.UTF-8
export LANG=en_AU.UTF-8
module load openmpi/2.1.6-mt
module load python3-as-python
module load hdf5/1.8.21p
module load geos/3.8.0
module load proj/6.2.1
module list
source ~/venv/py3.6/bin/activate
```
6. Log out of gadi and log in again.

**Subsequent logins**

Each time you log in, run `source ~/py36_gadi_setup.sh` to activate your Python 3 virtual environment.

## Clone HiPerSeis Repository

See instructions in the root level [README for HiPerSeis](https://github.com/GeoscienceAustralia/hiperseis/blob/develop/README.rst) to clone and initialize your local copy of the repository.

## Installing Package Depenencies

1. First update `pip` using `pip install --upgrade pip`
2. Install `pip-tools` using `pip install pip-tools`
3. Change to the directory where you have checked out HiPerSeis, i.e. the HiPerSeis root directory.
4. Recompile requirements using `pip-compile`
5. Install library requirements: `pip install -r requirements.txt`
6. Install library test requirements: `pip install -r tests/requirements.txt`

This default setup is sufficient for most use cases, and is intended to be sufficient for running unit tests.

## Add to PYTHONPATH

To use HiPerSeis in the checked out location, you will need to add the root HiPerSeis folder to your PYTHONPATH environment variable.  For example, if you checked out HiPerSeis to folder `dev/hiperseis` relative to your home directory, then in `bash` shell you need to execute the following shell command:
```
export PYTHONPATH=$HOME/dev/hiperseis
```

## Test HiPerSeis

To test your setup, in the root HiPerSeis folder enter `pytest` to run tests and check they pass.

## Advanced usage

Further libraries are required in order to use the full capabilities of `hiperseis`, in particular `basemap` cannot be trivially installed with a single `pip install` command. In future `basemap` will be removed in favour of `cartopy`.

**basemap library**

It is preferable to cease using the `basemap` library, as it is [deprecated in favor of `cartopy`](https://matplotlib.org/basemap/). If you still need to install it, then consider the following instructions.

@medlin01GA has cloned the relevant version of the `basemap` git repository and built it at path `/g/data/ha3/am7399/dev/basemap` on NCI. If you have to rebuild `basemap`, perform the optional `python setup.py build` step below.

To install `basemap` to your Python 3 environment:

1. Make sure you are in your Python 3 virtual environment set up according to the instructions above.
2. `cd /g/data/ha3/am7399/dev/basemap`
3. `export GEOS_DIR=$GEOS_ROOT`
4. `export PROJ_DIR=$PROJ_ROOT`
5. [OPTIONAL, if needed] `python setup.py build`
6. `pip install -e .` or `python setup.py install`
7. For some reason, for Python 3 setup this manual hack is required to get `basemap` importing correctly:
   1. `cd ~/venv/py3.6/lib/python3.6/site-packages/mpl_toolkits`
   2. Copy built basemap folder from source folder to your Python virtual environment under `site-packages/mpl_toolkits`: `cp -R /g/data/ha3/am7399/dev/basemap/lib/mpl_toolkits/basemap .`
8. To test `basemap` install, change to home directory (`cd ~`), and then verify that the following import works in your Python 3 virtual environment: `from mpl_toolkits.basemap import Basemap`

-------------------

## Technical Notes

* If you an error like `AttributeError: '_NamespacePath' object has no attribute 'sort'` upon import, then you need to update pip and setuptools: `pip install --upgrade pip setuptools`

----------------

