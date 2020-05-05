**Fei Zhang**

**May 2020**

This Wiki page describes how to configure, build, install, and test parallel h5py and PyASDF in NCI gadi system.

First login to NCI gadi system. 
Then run through the following procedure with some tweaks if necessary (such as use appropriate paths) 

## Load NCI-provided Modules

`module load hdf5/1.10.5p`

`module load openmpi/3.1.4`

`module load python3/3.7.4`

`fxz547@gadi-login-01 ~ $ module list`

 1) pbs   2) hdf5/1.10.5p   3) openmpi/3.1.4   4) intel-mkl/2019.3.199   5) python3/3.7.4


## Create a virtual environment

`fxz547@gadi-login-01 ~ $ python3 -m venv ~/VENV/para_h5py`


`fxz547@gadi-login-01 ~ $ source ~/VENV/para_h5py/bin/activate`

`(para_h5py) fxz547@gadi-login-01 ~ $ python3 -V`

Python 3.7.4

`(para_h5py) fxz547@gadi-login-01 $ pip install numpy mpi4py Cython`


## Download h5py stable version

`git clone https://github.com/h5py/h5py`

`cd h5py`

`git checkout 2.10.x`


## Modify the  setup_configure.py and setup_build.py to fix the HDF5 version letter “p”

**setup_configure.py** at line 46
> replace this line:        tpl = tuple(int(x) for x in s.split('.'))
>
> by this line:             tpl = tuple(int(x) for x in s.replace('p', '').split('.'))  

AND 

**setup_build.py** at line 199
> replace this line               'version': tuple(int(x) for x in config.hdf5_version.split('.')),
>
> by this line                    'version': tuple(int(x) for x in config.hdf5_version.replace('p', '').split('.')),



## SymLink the HDF5-Parallel binary libs to facilitate h5py-building

`(para_h5py) fxz547@gadi-login-01 ~/VENV $ mkdir mapdir_libhdf5`

`(para_h5py) fxz547@gadi-login-01 ~/VENV $ cd mapdir_libhdf5/`

`ln -s /apps/hdf5/1.10.5p/bin bin`

`ln -s /apps/hdf5/1.10.5p/include include`

`ln -s /apps/hdf5/1.10.5p/lib/ompi3 lib`

## Configure Build and Install H5py

`(para_h5py) fxz547@gadi-login-01 ~/VENV/mapdir_libhdf5 $ cd ~/github/h5py/`

`(para_h5py) fxz547@gadi-login-01 ~/github/h5py (2.10.x) $ python3 setup.py configure --mpi --hdf5=/home/547/fxz547/VENV/mapdir_libhdf5`

`(para_h5py) fxz547@gadi-login-01 ~/github/h5py (2.10.x) $ python3 setup.py build`

_This will take a couple of minutes to complete…… a lot of screen messages, warnings_

`(para_h5py) fxz547@gadi-login-01 ~/github/h5py (2.10.x) $  python3 setup.py install`

_A lot of file copying into VENV/para_h5py/lib/python3.7/site-packages/_


## Install PYASDF and PYTEST

`(para_h5py) fxz547@gadi-login-01 ~/github $ pip install pyasdf`

`(para_h5py) fxz547@gadi-login-01 ~/github $ pip install pytest`


## Installation Testings

### h5py unit-testing
`(para_h5py) fxz547@gadi-login-01 ~/github $ python3 -c "import h5py; h5py.run_tests()"`

> ===== 527 passed, 20 skipped, 3 xfailed, 1 warning in 35.33s ===========

### Test the h5py parallel-writer into a single hdf5 file 

> Run through the demo2.py as provided in http://docs.h5py.org/en/stable/mpi.html

### PyASDF unit-testings 

`(para_h5py) fxz547@gadi-login-01 ~/github $ python -m pyasdf.tests`

> ======  97 passed in 13.85s ===============

`(para_h5py) fxz547@gadi-login-01 ~/github $  python3 -c "import pyasdf; pyasdf.print_sys_info()"`

* Parallel I/O support: **True**


## Integration Testings

* Test parallel MPI phase picker using [PBS job script](https://github.com/GeoscienceAustralia/hiperseis/tree/develop/seismic/pick_harvester)

## Dependency Diagram

This diagram can be useful to understand the installation order, basically working from the bottom up from the least dependent to the most dependent (in this case, netCDF4 and pyasdf).


![Libraries and Packages Relationship](https://raw.githubusercontent.com/wiki/GeoscienceAustralia/hiperseis/images/h5py_pyasdf_dependency_diagram.png)