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

1. Make sure you have run `source ~/py2_raijin_setup.sh` immediately after login.
2. It is a good idea to verify you are seeing the correct versions of `python` and `pip`. Confirm that `which python` and `which pip` return paths to your `venv/py2.7.11/bin` folder.
3. It is suggested at first to update `pip` using `pip install --upgrade pip`.
4. For installing subsequent libraries using `pip`, it is highly recommended to always use the `--no-cache-dir` option to prevent `pip` from locally caching library downloads, as this can use up a lot of the very limited user home directory disk quota.
5. This is not necessarily an exhaustive list of packages to install and the user should check the `requirements.txt` files in modules of the `hiperseis` library.  `pip install` the following packages (doing them one or two at a time can make it easier to build up your environment incrementally and isolate installation problems more easily):
```
pip install --no-cache-dir numpy
pip install --no-cache-dir pandas
pip install --no-cache-dir click scipy
pip install --no-cache-dir Cython
pip install --no-cache-dir pyproj==1.9.6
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

@medlin01GA has built this for users operating under project storage code `ha3`. For such users, add the following to your `.bashrc` or `.profile` file:
```
export GEOS_DIR=/g/data/ha3/am7399/local
```

**proj library**

@medlin01GA has built this for users operating under project storage code `ha3`. For such users, add the following to your `.bashrc` or `.profile` file:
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

Make sure `PROJ_DIR` and `GEOS_DIR` environment variables have been set as shown above. @medlin01GA has cloned the relevant version of the `basemap` git repository and built it at path `/g/data/ha3/am7399/dev/basemap` on NCI. If you have to rebuild `basemap`, firstly make sure `PROJ_DIR` and `PROJ_LIB` are set to `/g/data/ha3/am7399/local`, then run `python setup build` before the `pip install` step below.

To install `basemap` to your Python 2 environment:

1. Make sure you are in your Python 2 virtual environment set up according to the instructions above.
2. `cd /g/data/ha3/am7399/dev/basemap`
3. `pip install -e .`
4. `basemap` requires further manual steps to install properly: ``  ?? something to do with `pyproj.datadir.get_data_dir()` for pyproj 2.2.1 (on Raijin) vs `pyproj.datadir.pyproj_datadir` for pyproj 1.9.6 on VDI


### NCI setup summary

If the above steps succeeded, you should be ready to use Python 2 on NCI with the `hiperseis` library.

-------------------

## Technical Notes

* A system build of `basemap` is installed on VDI, however this is not usable because it overrides numpy>=1.16 with a much older numpy==1.11 which does not meet minimum requirements for other Python libraries.
* `pyproj` library version must be kept below version 2.x, as the 2.x series of `pyproj` break `basemap` interaction with the PROJ4 library.
