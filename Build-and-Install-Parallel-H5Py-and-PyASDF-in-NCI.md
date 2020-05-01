# How to build parallel h5py and PyASDF in NCI gadi system

Fei Zhang 
May 2020

## Module load NCI provided libraries

 module load hdf5/1.10.5p
 module load openmpi/3.1.4
 module load python3/3.7.4

fxz547@gadi-login-01 ~ $ module list
Currently Loaded Modulefiles:
 1) pbs   2) hdf5/1.10.5p   3) openmpi/3.1.4   4) intel-mkl/2019.3.199   5) python3/3.7.4


## Create a virtual environment

fxz547@gadi-login-01 ~ $ python3 -m venv ~/VENV/para_h5py
fxz547@gadi-login-01 ~ $ ls VENV/
hiperseis  para_h5py
fxz547@gadi-login-01 ~ $ source ~/VENV/para_h5py/bin/activate
(para_h5py) fxz547@gadi-login-01 ~ $ python3 -V
Python 3.7.4

(para_h5py) fxz547@gadi-login-01 $ pip install numpy mpi4py Cython

(para_h5py) fxz547@gadi-login-01 $ pip list
Package    Version
---------- -------
Cython     0.29.17
mpi4py     3.0.3
numpy      1.18.3
pip        19.0.3
setuptools 40.8.0
