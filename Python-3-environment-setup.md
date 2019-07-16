# Python 3 setup

## General platform

TBD - this section describes setup in an environment where you need to install/build all 3rd party components yourself.

### Linux

TBD

### Windows

TBD. Anaconda distribution is recommended.

Windows notes:
* `toeplitz` library may not work on Windows - this is an issue yet to be resolved
* Instead of `tables`, under Windows do `pip install pytables`

## NCI

This section describes setup on the Australian [National Computational Infrastructure (NCI)](https://nci.org.au) facilities. NCI has two primary high end computational resource platforms - [Raijin](https://nci.org.au/systems-services/peak-system/raijin/) for batch HPC computation, and [VDI](https://nci.org.au/services/vdi/) for interactive development and analysis. Below are documented the setup steps for Python 3 on each of these platforms.

Note that on VDI, a compatible environment has only been established for Python 3.5.2, whereas on Raijin one needs to use Python 3.6.2.

### VDI

**Initial setup of Python 3 virtual environment:**

Start from a freshly opened terminal window on VDI.

1. In home directory, `mkdir venv` if this folder does not yet exist.
2. `module purge`
3. `module load python3/3.5.2`
4. `python3 -m venv venv/py3.5.2`
5. Create a new file in your VDI home directory named `py3_vdi_setup.sh` and paste the following into it:
```
module purge
module load git
module load gcc/4.9.0
module load python3/3.5.2
module load cython/0.24-py3.5
module load mpi4py/2.0.0-ompi-1.8.4-py3.5
module load libspatialindex/1.8.5
module list
source ~/venv/py3.5.2/bin/activate
```
6. Log out of VDI terminal and log in again.
7. Each time you log in, run `source ~/py3_vdi_setup.sh` to activate your Python 3 virtual environment.

For remainder of setup, follow instructions under **Installation of libraries to Python 3 virtual environment** below.

### Raijin

**Initial setup of Python 3 virtual environment:**

Start from a fresh login on raijin.nci.org.au

1. In home directory, `mkdir venv` if this folder does not yet exist.
2. `module purge`
3. `module load python3/3.6.2`
4. `python3 -m venv venv/py3.6.2`
5. Create a new file in your Raijin home directory named `py3_raijin_setup.sh` and paste the following into it:
 ```
export LC_ALL=en_AU.UTF-8
export LANG=en_AU.UTF-8
module load git/2.9.5
module load gcc/4.9.0
module load python3/3.6.2
module load mpi4py/3.0.0-py36-omp10.2
module load hdf5/1.8.14p
module list
source ~/venv/py3.6.2/bin/activate
```
6. Log out of raijin and log in again.
7. Each time you log in, run `source ~/py3_raijin_setup.sh` to activate your Python 3 virtual environment.

**Installation of libraries to Python 3 virtual environment:**

1. Make sure you have run `source ~/py3_raijin_setup.sh` immediately after login.
2. It is a good idea to verify you are seeing the correct versions of `python` and `pip`. Confirm that `which python` and `which pip` return paths to your `venv/py3.6.2/bin` folder.
3. It is suggested at first to update `pip` using `pip install --upgrade pip`.
4. For installing subsequent libraries using `pip`, it is highly recommended to always use the `--no-cache-dir` option to prevent `pip` from locally caching library downloads, as this can use up a lot of the very limited user home directory disk quota.
5. This is not necessarily an exhaustive list of packages to install and the user should check the `requirements.txt` files in modules of the `hiperseis` library.  `pip install` the following packages (doing them one or two at a time can make it easier to build up your environment incrementally and isolate installation problems more easily):
```
pip install --no-cache-dir numpy
pip install --no-cache-dir pandas
pip install --no-cache-dir click scipy
pip install --no-cache-dir Cython
pip install --no-cache-dir dask decorator joblib distributed
pip install --no-cache-dir fastdtw
pip install --no-cache-dir matplotlib
pip install --no-cache-dir obspy
pip install --no-cache-dir toeplitz
pip install --no-cache-dir netcdf4
pip install --no-cache-dir mpi4py
pip install --no-cache-dir h5py
pip install --no-cache-dir obspyh5
pip install --no-cache-dir pathlib2
pip install --no-cache-dir pyasdf
pip install --no-cache-dir pytz tqdm
pip install --no-cache-dir Rtree
pip install --no-cache-dir requests
pip install --no-cache-dir tables
pip install --no-cache-dir ujson
pip install --no-cache-dir xarray
pip install --no-cache-dir shapely
pip install --no-cache-dir geographiclib
pip install --no-cache-dir scikit-learn
```

Further libraries are required in order to use the full capabilities of `hiperseis`, and in particular `basemap`, `geos`, `proj` and `rf` libraries cannot be trivially installed with a single `pip install` command.

**geos library**

@medlin01GA has built this for users operating under project storage code `ha3`. For such users, add the following to your `.bashrc` file:
```
export GEOS_DIR=/g/data/ha3/am7399/local
```

**proj library**

@medlin01GA has built this for users operating under project storage code `ha3`. For such users, add the following to your `.bashrc` file:
```
export PROJ_DIR=/g/data/ha3/am7399/local
export PATH=$PROJ_DIR/bin:$PATH
```

**rf library**

`rf` depends on `cartopy` which depends on `proj`, so before installing `rf` we make sure `cartopy` is installed. At the command line, make a shell script file containing the following commands:
```
if [ -n "$PROJ_DIR" ]; then
  export PROJ_DIR=/g/data/ha3/am7399/local
fi

export C_INCLUDE_PATH=$C_INCLUDE_PATH:$PROJ_DIR/include
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$PROJ_DIR/lib
export LD_RUN_PATH=$LD_RUN_PATH:$PROJ_DIR/share
export LIBRARY_PATH=$LIBRARY_PATH:$PROJ_DIR/lib

pip install --no-cache-dir cartopy
```

1. Run the above shell script and verify that `cartopy` installs successfully.
2. Finally, install `rf` using `pip install --no-cache-dir rf`

**basemap library**

TBD - for Python 3, basemap requires minimum of version 6.1.0 of proj

### NCI setup summary

If the above steps succeeded, you should be ready to use Python 3 on NCI with the `hiperseis` library.
