**Fei Zhang**

**May 2020**

This Wiki page describes how to configure, build, install, and test parallel h5py and PyASDF in NCI gadi system.

First you have to login to NCI gadi system. Then following the following procedure with some tweaks (such as use the appropriate paths) 


## Module load NCI provided libraries

*  module load hdf5/1.10.5p
*  module load openmpi/3.1.4
*  module load python3/3.7.4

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



## Download h5py and tweek as necessary

git clone https://github.com/h5py/h5py 
cd h5py
git checkout 2.10.x


## Modify the  setup_configure.py to fix the version letter “p”

setup_configure.py

@@ -43,7 +43,7 @@ def validate_version(s):
     """ Ensure that s contains an X.Y.Z format version string, or ValueError.
     """
     try:
-        tpl = tuple(int(x) for x in s.split('.'))
+        tpl = tuple(int(x) for x in s.replace('p', '').split('.'))
         if len(tpl) != 3: raise ValueError
     except Exception:
         raise ValueError("HDF5 version string must be in X.Y.Z format")


     def __init__(self):
         self.hdf5 = os.environ.get('HDF5_DIR')
         self.hdf5_version = os.environ.get('HDF5_VERSION')
+        self.hdf5_version = self.hdf5_version.replace('p', '')
         self.mpi = os.environ.get('HDF5_MPI') == "ON"

AND 
setup_build.py

@@ -196,7 +196,7 @@ DEF COMPLEX256_SUPPORT = %(complex256_support)s
                 s %= {
                     'mpi': bool(config.mpi),
                     'mpi4py_v2': bool(v2),
-                    'version': tuple(int(x) for x in config.hdf5_version.split('.')),
+                    'version': tuple(int(x) for x in config.hdf5_version.replace('p', '').split('.')),
                     'complex256_support': hasattr(numpy, 'complex256')
                 }
                 s = s.encode('utf-8')




## SymLink the HDF5-Parallel binary libs which are required by h5py

(para_h5py) fxz547@gadi-login-01 ~/VENV $ mkdir mapdir_libhdf5
(para_h5py) fxz547@gadi-login-01 ~/VENV $ cd mapdir_libhdf5/
ln -s /apps/hdf5/1.10.5p/bin bin
ln -s /apps/hdf5/1.10.5p/include include
ln -s /apps/hdf5/1.10.5p/lib/ompi3 lib

Configure Build and Install H5py

(para_h5py) fxz547@gadi-login-01 ~/VENV/mapdir_libhdf5 $ cd ~/github/h5py/
(para_h5py) fxz547@gadi-login-01 ~/github/h5py (2.10.x) $ python3 setup.py configure --mpi --hdf5=/home/547/fxz547/VENV/mapdir_libhdf5
running configure
********************************************************************************
                       Summary of the h5py configuration

    Path to HDF5: '/home/547/fxz547/VENV/mapdir_libhdf5'
    HDF5 Version: '1.10.5'
     MPI Enabled: True
Rebuild Required: True

********************************************************************************
(para_h5py) fxz547@gadi-login-01 ~/github/h5py (2.10.x) $ python3 setup.py build

This will take a couple of minutes to complete…… a lot of screen messages, warnings

(para_h5py) fxz547@gadi-login-01 ~/github/h5py (2.10.x) $  python3 setup.py install
…….
A lot of file copying into VENV/para_h5py/lib/python3.7/site-packages/
…………………...

(para_h5py) fxz547@gadi-login-01 ~/github/h5py (2.10.x) $ pip list
Package    Version
---------- -------
Cython     0.29.17
h5py       2.10.0
mpi4py     3.0.3
numpy      1.18.3
pip        19.0.3
setuptools 40.8.0
six        1.14.0
Install PYASDF and PYTEST

(para_h5py) fxz547@gadi-login-01 ~/github $ pip install pyasdf

(para_h5py) fxz547@gadi-login-01 ~/github $ pip install pytest


(para_h5py) fxz547@gadi-login-01 ~/github $ pip list
Package            Version
------------------ ----------
attrs              19.3.0
certifi            2020.4.5.1
chardet            3.0.4
colorama           0.4.3
cycler             0.10.0
Cython             0.29.17
decorator          4.4.2
dill               0.3.1.1
future             0.18.2
h5py               2.10.0
idna               2.9
importlib-metadata 1.6.0
isodate            0.6.0
kiwisolver         1.2.0
lxml               4.5.0
matplotlib         3.2.1
more-itertools     8.2.0
mpi4py             3.0.3
networkx           2.4
numpy              1.18.3
obspy              1.2.1
packaging          20.3
pip                19.0.3
pluggy             0.13.1
prov               1.5.3
py                 1.8.1
pyasdf             0.6.1
pyparsing          2.4.7
pytest             5.4.1
python-dateutil    2.8.1
rdflib             5.0.0
requests           2.23.0
scipy              1.4.1
setuptools         40.8.0
six                1.14.0
SQLAlchemy         1.3.16
urllib3            1.25.9
wcwidth            0.1.9
zipp               3.1.0




## Installation Testings


(para_h5py) fxz547@gadi-login-01 ~/github $  python3 -c "import pyasdf; pyasdf.print_sys_info()"
--------------------------------------------------------------------------
WARNING: There was an error initializing an OpenFabrics device.

  Local host:   gadi-login-01
  Local device: mlx5_0
--------------------------------------------------------------------------
pyasdf version 0.6.1
===============================================================================
CPython 3.7.4, compiler: GCC 8.2.1 20180905 (Red Hat 8.2.1-3)
Linux 4.18.0-147.5.1.el8.nci.x86_64 64bit
Machine: x86_64, Processor: x86_64 with 48 cores
===============================================================================
HDF5 version 1.10.5, h5py version: 2.10.0
MPI: Open MPI, version: 3.1.4, mpi4py version: 3.0.3
Parallel I/O support: True
Problematic multiprocessing: None
===============================================================================
Other_modules:
        dill: 0.3.1.1
        lxml: 4.5.0
        numpy: 1.18.3
        obspy: 1.2.1
        prov: 1.5.3
        scipy: 1.4.1



(para_h5py) fxz547@gadi-login-01 ~/github $ python -m pyasdf.tests
--------------------------------------------------------------------------
WARNING: There was an error initializing an OpenFabrics device.

  Local host:   gadi-login-01
  Local device: mlx5_0
--------------------------------------------------------------------------
=============================================== test session starts ===============================================
platform linux -- Python 3.7.4, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/547/fxz547
collected 97 items

../VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_asdf_data_set.py .......................... [ 26%]
.................................................                                                           [ 77%]
../VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_inventory_utils.py ....                     [ 81%]
../VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_query.py ............                       [ 93%]
../VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_scripts.py ..                               [ 95%]
../VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_utils.py ....                               [100%]

=============================== 97 passed in 13.85s ========================


(para_h5py) fxz547@gadi-login-01 ~/github $ python3
Python 3.7.4 (default, Nov  6 2019, 12:34:08)
[GCC 8.2.1 20180905 (Red Hat 8.2.1-3)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import h5py
--------------------------------------------------------------------------
WARNING: There was an error initializing an OpenFabrics device.

  Local host:   gadi-login-01
  Local device: mlx5_0
--------------------------------------------------------------------------
>>> h5py.run_tests()
=============================================== test session starts ===============================================
platform linux -- Python 3.7.4, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/547/fxz547/github/h5py, inifile: pytest.ini
--------------------------------------------------------------------------
WARNING: There was an error initializing an OpenFabrics device.

  Local host:   gadi-login-01
  Local device: mlx5_0
--------------------------------------------------------------------------
collected 553 items

h5py/tests/test_attribute_create.py ....                                                                    [  0%]
h5py/tests/test_attrs.py ................s                                                                  [  3%]
h5py/tests/test_attrs_data.py ....................                                                          [  7%]
h5py/tests/test_base.py .....                                                                               [  8%]
h5py/tests/test_completions.py ..                                                                           [  8%]
h5py/tests/test_dataset.py .........x.................................................................x.... [ 23%]
.......................                                                                                     [ 27%]
h5py/tests/test_dataset_getitem.py .................................................x...................... [ 40%]
..............                                                                                              [ 42%]
h5py/tests/test_dataset_swmr.py ssss..........                                                              [ 45%]
h5py/tests/test_datatype.py ..                                                                              [ 45%]
h5py/tests/test_deprecation.py .                                                                            [ 45%]
h5py/tests/test_dimension_scales.py ....s................                                                   [ 49%]
h5py/tests/test_dims_dimensionproxy.py .                                                                    [ 49%]
h5py/tests/test_dtype.py ................ssss                                                               [ 53%]
h5py/tests/test_errors.py F..                                                                               [ 54%]
h5py/tests/test_file.py ..................ssss..............................                                [ 63%]
h5py/tests/test_file2.py .................                                                                  [ 66%]
h5py/tests/test_file_image.py ..                                                                            [ 66%]
h5py/tests/test_filters.py ...                                                                              [ 67%]
h5py/tests/test_group.py .................................ssssss........................................... [ 82%]
........                                                                                                    [ 83%]
h5py/tests/test_h5.py .....                                                                                 [ 84%]
h5py/tests/test_h5d_direct_chunk.py ....                                                                    [ 85%]
h5py/tests/test_h5f.py .....                                                                                [ 86%]
h5py/tests/test_h5p.py ........                                                                             [ 87%]
h5py/tests/test_h5pl.py ......                                                                              [ 88%]
h5py/tests/test_h5t.py ....                                                                                 [ 89%]
h5py/tests/test_objects.py ...                                                                              [ 90%]
h5py/tests/test_selections.py ....                                                                          [ 90%]
h5py/tests/test_slicing.py ........................                                                         [ 95%]
h5py/tests/test_threads.py ..                                                                               [ 95%]
h5py/tests/test_vds/test_highlevel_vds.py ......                                                            [ 96%]
h5py/tests/test_vds/test_lowlevel_vds.py ...                                                                [ 97%]
h5py/tests/test_vds/test_virtual_source.py ................                                                 [100%]

==================================================== FAILURES =====================================================
______________________________________________ test_unsilence_errors ______________________________________________

tmp_path = PosixPath('/scratch/ha3/fxz547/tmp/pytest-of-fxz547/pytest-2/test_unsilence_errors0')
capfd = <_pytest.capture.CaptureFixture object at 0x7ff3fd88bf90>

    def test_unsilence_errors(tmp_path, capfd):
        """Chech that HDF5 errors can be mute/unmute from h5py"""
        filename = tmp_path / 'test.h5'

        # Unmute HDF5 errors
        try:
            h5py._errors.unsilence_errors()

            _access_not_existing_object(filename)
            captured = capfd.readouterr()
>           assert captured.err != ''
E           AssertionError: assert '' != ''
E            +  where '' = CaptureResult(out='', err='').err

../VENV/para_h5py/lib/python3.7/site-packages/h5py-2.10.0-py3.7-linux-x86_64.egg/h5py/tests/test_errors.py:37: AssertionError
================================================ warnings summary =================================================
tests/test_dataset_getitem.py::Test1DZeroFloat::test_mask
  /home/547/fxz547/VENV/para_h5py/lib/python3.7/site-packages/h5py-2.10.0-py3.7-linux-x86_64.egg/h5py/_hl/dataset.py:533: DeprecationWarning: The truth value of an empty array is ambiguous. Returning False, but in future this will result in an error. Use `array.size > 0` to check that an array is not empty.
    if args == (Ellipsis,) or args == tuple():

-- Docs: https://docs.pytest.org/en/latest/warnings.html
============================================= short test summary info =============================================
FAILED h5py/tests/test_errors.py::test_unsilence_errors - AssertionError: assert '' != ''
======================== 1 failed, 529 passed, 20 skipped, 3 xfailed, 1 warning in 15.67s =========================


(para_h5py) fxz547@gadi-login-02 /g/data/ha3/Passive/Software $ python3 -c "import pyasdf; pyasdf.print_sys_info()"
--------------------------------------------------------------------------
WARNING: There was an error initializing an OpenFabrics device.

  Local host:   gadi-login-02
  Local device: mlx5_0
--------------------------------------------------------------------------
pyasdf version 0.6.1
===============================================================================
CPython 3.7.4, compiler: GCC 8.2.1 20180905 (Red Hat 8.2.1-3)
Linux 4.18.0-147.5.1.el8.nci.x86_64 64bit
Machine: x86_64, Processor: x86_64 with 48 cores
===============================================================================
HDF5 version 1.10.5, h5py version: 2.10.0
MPI: Open MPI, version: 3.1.4, mpi4py version: 3.0.3
Parallel I/O support: True
Problematic multiprocessing: None
===============================================================================
Other_modules:
	dill: 0.3.1.1
	lxml: 4.5.0
	numpy: 1.18.3
	obspy: 1.2.1
	prov: 1.5.3
	scipy: 1.4.1
(para_h5py) fxz547@gadi-login-02 /g/data/ha3/Passive/Software $ python -m pyasdf.tests
--------------------------------------------------------------------------
WARNING: There was an error initializing an OpenFabrics device.

  Local host:   gadi-login-02
  Local device: mlx5_0
--------------------------------------------------------------------------
=========================================================== test session starts ===========================================================
platform linux -- Python 3.7.4, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /g/data/ha3/Passive/Software
collected 97 items                                                                                                                        

VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_asdf_data_set.py ..................................................... [ 54%]
......................                                                                                                              [ 77%]
VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_inventory_utils.py ....                                                [ 81%]
VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_query.py ............                                                  [ 93%]
VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_scripts.py ..                                                          [ 95%]
VENV/para_h5py/lib/python3.7/site-packages/pyasdf/tests/test_utils.py ....                                                          [100%]
================= 97 passed in 27.57s ===========================================================
(para_h5py) fxz547@gadi-login-02 /g/data/ha3/Passive/Software $ python3
Python 3.7.4 (default, Nov  6 2019, 12:34:08) 
[GCC 8.2.1 20180905 (Red Hat 8.2.1-3)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import h5py
--------------------------------------------------------------------------
WARNING: There was an error initializing an OpenFabrics device.

  Local host:   gadi-login-02
  Local device: mlx5_0
--------------------------------------------------------------------------
>>> h5py.run_tests()
=========================================================== test session starts ===========================================================
platform linux -- Python 3.7.4, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /g/data/ha3/Passive/Software/h5py, inifile: pytest.ini
--------------------------------------------------------------------------
WARNING: There was an error initializing an OpenFabrics device.

  Local host:   gadi-login-02
  Local device: mlx5_0
--------------------------------------------------------------------------
collected 550 items                                                                                                                       

h5py/tests/test_attribute_create.py ....                                                                                            [  0%]
h5py/tests/test_attrs.py ................s                                                                                          [  3%]
h5py/tests/test_attrs_data.py ....................                                                                                  [  7%]
h5py/tests/test_base.py .....                                                                                                       [  8%]
h5py/tests/test_completions.py ..                                                                                                   [  8%]
h5py/tests/test_dataset.py .........x.................................................................x...........................  [ 27%]
h5py/tests/test_dataset_getitem.py .................................................x....................................           [ 43%]
h5py/tests/test_dataset_swmr.py ssss..........                                                                                      [ 45%]
h5py/tests/test_datatype.py ..                                                                                                      [ 46%]
h5py/tests/test_deprecation.py .                                                                                                    [ 46%]
h5py/tests/test_dimension_scales.py ....s................                                                                           [ 50%]
h5py/tests/test_dims_dimensionproxy.py .                                                                                            [ 50%]
h5py/tests/test_dtype.py ................ssss                                                                                       [ 53%]
h5py/tests/test_file.py ..................ssss..............................                                                        [ 63%]
h5py/tests/test_file2.py .................                                                                                          [ 66%]
h5py/tests/test_file_image.py ..                                                                                                    [ 66%]
h5py/tests/test_filters.py ...                                                                                                      [ 67%]
h5py/tests/test_group.py .................................ssssss...................................................                 [ 83%]
h5py/tests/test_h5.py .....                                                                                                         [ 84%]
h5py/tests/test_h5d_direct_chunk.py ....                                                                                            [ 85%]
h5py/tests/test_h5f.py .....                                                                                                        [ 86%]
h5py/tests/test_h5p.py ........                                                                                                     [ 87%]
h5py/tests/test_h5pl.py ......                                                                                                      [ 88%]
h5py/tests/test_h5t.py ....                                                                                                         [ 89%]
h5py/tests/test_objects.py ...                                                                                                      [ 90%]
h5py/tests/test_selections.py ....                                                                                                  [ 90%]
h5py/tests/test_slicing.py ........................                                                                                 [ 95%]
h5py/tests/test_threads.py ..                                                                                                       [ 95%]
h5py/tests/test_vds/test_highlevel_vds.py ......                                                                                    [ 96%]
h5py/tests/test_vds/test_lowlevel_vds.py ...                                                                                        [ 97%]
h5py/tests/test_vds/test_virtual_source.py ................                                                                         [100%]

============================================================ warnings summary =============================================================
tests/test_dataset_getitem.py::Test1DZeroFloat::test_mask
  /g/data/ha3/Passive/Software/VENV/para_h5py/lib/python3.7/site-packages/h5py-2.10.0-py3.7-linux-x86_64.egg/h5py/_hl/dataset.py:533: DeprecationWarning: The truth value of an empty array is ambiguous. Returning False, but in future this will result in an error. Use `array.size > 0` to check that an array is not empty.
    if args == (Ellipsis,) or args == tuple():

-- Docs: https://docs.pytest.org/en/latest/warnings.html
=============== 527 passed, 20 skipped, 3 xfailed, 1 warning in 35.33s ===========


Test the h5py parallel-writer into a single.hdf5 

See the demo2.py in http://docs.h5py.org/en/stable/mpi.html



