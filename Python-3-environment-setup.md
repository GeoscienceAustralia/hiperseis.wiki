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

Make sure `PROJ_DIR` and `GEOS_DIR` environment variables have been set as shown above. @medlin01GA has cloned the relevant version of the `basemap` git repository and built it at path `/g/data/ha3/am7399/dev/basemap` on NCI. If you have to rebuild `basemap`, firstly make sure `PROJ_DIR` and `PROJ_LIB` are set to `/g/data/ha3/am7399/local`, then run `python setup.py build` before the `pip install` step below.

To install `basemap` to your Python 3 environment:

1. Make sure you are in your Python 3 virtual environment set up according to the instructions above.
2. `cd /g/data/ha3/am7399/dev/basemap`
3. `pip install -e .`
4. For some reason, for Python 3 setup this manual hack is required to get `basemap` importing correctly:
   1. `cd ~/venv/py3.6.2/lib/python3.6/site-packages/mpl_toolkits`  <-- NOTE: On VDI, replace "python3.6" here with "python3.5"
   2. Manually create symbolic link: `ln -s /g/data/ha3/am7399/dev/basemap/lib/mpl_toolkits/basemap basemap`
5. To test basemap install, change to home directory (`cd ~`), and then verify that the following import works in your Python 3 virtual environment: `from mpl_toolkits.basemap import Basemap`



### NCI setup summary

If the above steps succeeded, you should be ready to use Python 3 on NCI with the `hiperseis` library.

----------------

Last known **VDI** working library set:
```
Package                  Version    
------------------------ -----------
adjustText               0.7.3      
alabaster                0.7.12     
asciitree                0.3.3      
atomicwrites             1.3.0      
attrs                    18.2.0     
Babel                    2.6.0      
backcall                 0.1.0      
basemap                  1.2.0      
beautifulsoup4           4.7.1      
bleach                   3.1.0      
Bottleneck               1.2.1      
Cartopy                  0.17.0     
certifi                  2018.11.29 
cftime                   1.0.3.4    
chardet                  3.0.4      
Click                    7.0        
cloudpickle              1.2.1      
colorama                 0.4.1      
colorcet                 2.0.1      
coverage                 4.5.3      
cycler                   0.10.0     
Cython                   0.24       
dask                     2.1.0      
decorator                4.3.0      
defusedxml               0.5.0      
Deprecated               1.2.5      
descartes                1.1.0      
dill                     0.2.8.2    
distributed              2.1.0      
docopt                   0.6.2      
docutils                 0.14       
entrypoints              0.3        
fastdtw                  0.3.2      
fasteners                0.14.1     
flake8                   3.7.5      
future                   0.17.1     
geographiclib            1.49       
graphviz                 0.10.1     
h5py                     2.9.0      
HeapDict                 1.0.0      
idna                     2.8        
imagesize                1.1.0      
importlib-metadata       0.15       
ipdb                     0.11       
ipykernel                5.1.0      
ipython                  7.2.0      
ipython-genutils         0.2.0      
ipywidgets               7.5.0      
isodate                  0.6.0      
jedi                     0.13.2     
Jinja2                   2.10       
joblib                   0.13.1     
json5                    0.8.5      
jsonschema               3.0.1      
jupyter                  1.0.0      
jupyter-client           5.2.4      
jupyter-console          6.0.0      
jupyter-core             4.4.0      
jupyterlab               1.0.2      
jupyterlab-server        1.0.0      
kiwisolver               1.0.1      
line-profiler            2.1.2      
llvmlite                 0.27.0     
lxml                     4.3.0      
MarkupSafe               1.1.0      
matplotlib               3.0.3      
mccabe                   0.6.1      
mistune                  0.8.4      
mock                     2.0.0      
monotonic                1.5        
more-itertools           6.0.0      
mpi4py                   2.0.0      
msgpack                  0.6.1      
nbconvert                5.4.0      
nbformat                 4.4.0      
netCDF4                  1.4.2      
networkx                 2.2        
nodejs                   0.1.1      
nose                     1.3.7      
notebook                 5.7.4      
npm                      0.1.1      
numba                    0.42.0     
numcodecs                0.6.3      
numexpr                  2.6.9      
numpy                    1.16.4     
obspy                    1.1.0      
obspyh5                  0.3.2      
optional-django          0.1.0      
packaging                19.0       
pandas                   0.23.4     
pandoc                   1.0.2      
pandocfilters            1.4.2      
param                    1.9.0      
parso                    0.3.1      
pathlib2                 2.3.3      
pbr                      5.1.2      
pexpect                  4.6.0      
pickleshare              0.7.5      
Pillow                   5.4.1      
pip                      19.1.1     
pluggy                   0.12.0     
ply                      3.11       
prometheus-client        0.5.0      
prompt-toolkit           2.0.7      
prov                     1.5.3      
psutil                   5.6.1      
ptyprocess               0.6.0      
py                       1.8.0      
pyasdf                   0.4.0      
pycodestyle              2.5.0      
pyct                     0.4.6      
Pydap                    3.2.2      
pyevtk                   1.1.1      
pyflakes                 2.1.0      
Pygments                 2.3.1      
pyparsing                2.3.1      
pyproj                   1.9.6      
pyrsistent               0.15.3     
pyshp                    2.0.1      
pytest                   4.5.0      
python-dateutil          2.7.5      
pytz                     2018.9     
PyYAML                   5.1        
pyzmq                    17.1.2     
qtconsole                4.4.3      
rdflib                   4.2.2      
requests                 2.21.0     
requests-mock            1.6.0      
rf                       0.7.0      
Rtree                    0.8.3      
scikit-learn             0.20.2     
scipy                    1.2.0      
seaborn                  0.9.0      
Send2Trash               1.5.0      
setuptools               23.2.1     
Shapely                  1.6.4.post2
six                      1.12.0     
sklearn                  0.0        
snowballstemmer          1.2.1      
sortedcontainers         2.1.0      
soupsieve                1.9.1      
Sphinx                   1.8.4      
sphinxcontrib-websupport 1.1.0      
SQLAlchemy               1.2.16     
tables                   3.4.4      
tblib                    1.4.0      
terminado                0.8.1      
testpath                 0.4.2      
toeplitz                 0.1.4      
toolz                    0.9.0      
tornado                  5.1.1      
tqdm                     4.29.1     
traitlets                4.3.2      
ujson                    1.35       
urllib3                  1.24.1     
wcwidth                  0.1.7      
webencodings             0.5.1      
WebOb                    1.8.5      
widgetsnbextension       3.5.0      
wrapt                    1.11.1     
xarray                   0.12.1     
yappi                    0.99       
zarr                     2.3.1      
zict                     1.0.0      
zipp                     0.5.1      
```

Last known **Raijin** working library set:
```
Package            Version
------------------ -----------
atomicwrites       1.3.0
attrs              19.1.0
basemap            1.2.0
Cartopy            0.17.0
certifi            2019.6.16
cftime             1.0.3.4
chardet            3.0.4
Click              7.0
cloudpickle        1.2.1
colorama           0.4.1
cycler             0.10.0
Cython             0.29.11
dask               2.0.0
decorator          4.4.0
dill               0.3.0
distributed        2.1.0
entrypoints        0.3
fastdtw            0.3.2
flake8             3.7.7
future             0.17.1
geographiclib      1.49
h5py               2.9.0
HeapDict           1.0.0
idna               2.8
importlib-metadata 0.18
isodate            0.6.0
joblib             0.13.2
kiwisolver         1.1.0
lxml               4.3.4
matplotlib         3.1.1
mccabe             0.6.1
mock               3.0.5
more-itertools     7.1.0
mpi4py             3.0.1a0
msgpack            0.6.1
netCDF4            1.5.1.2
networkx           2.3
numexpr            2.6.9
numpy              1.16.4
obspy              1.1.1
obspyh5            0.4.1
packaging          19.0
pandas             0.24.2
pathlib2           2.3.4
pip                19.1.1
pluggy             0.12.0
prov               1.5.3
psutil             5.6.3
py                 1.8.0
pyasdf             0.4.0
pycodestyle        2.5.0
pyflakes           2.1.1
pyparsing          2.4.0
pyshp              2.1.0
pytest             5.0.0
python-dateutil    2.8.0
pytz               2019.1
PyYAML             5.1.1
rdflib             4.2.2
requests           2.22.0
rf                 0.7.0
Rtree              0.8.3
scikit-learn       0.21.2
scipy              1.3.0
setuptools         28.8.0
Shapely            1.6.4.post2
six                1.12.0
sortedcontainers   2.1.0
SQLAlchemy         1.3.5
tables             3.5.2
tblib              1.4.0
toeplitz           0.3.0
toolz              0.9.0
tornado            6.0.3
tqdm               4.32.2
ujson              1.35
urllib3            1.25.3
wcwidth            0.1.7
xarray             0.12.2
zict               1.0.0
zipp               0.5.1
```
