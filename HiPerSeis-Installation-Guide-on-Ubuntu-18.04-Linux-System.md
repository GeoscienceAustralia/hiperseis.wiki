This guide describes how to install and set up HiPerSeis in a Ubuntu-18.04 Linux Desktop.

There are different ways to setup a develop environment for a Python package such as HiPerSeis. Here we recommend to use Pythons virtual environments.

First, decide to make a directory where you would like to store your Python3 virtual environments.

Make a directory Py3Venvs in your home:
mkdir ~/Py3Venvs

python3 -m venv ~/Py3Venvs/hiperseis

source ~/Py3Venvs/hiperseis/bin/activate

Check to make sure you are use the virtualenv

which python
python -V
which pip
pip list

Obtain the source code by cloning the repository

git clone https://github.com/GeoscienceAustralia/hiperseis.git
cd hiperseis
git pull
git submodule init
git submodule update

Setup ellip-corr

pip install numpy
export ELLIPCORR=~/Githubz/hiperseis/ellip-corr
python setup.py install
python setup.py test

python seismic/traveltime/test_ellipcorr.py 

Install the HiPerSeis

pip install -e .[dev]

This may take a few mintues, as it needs to download and install a lot of dependency packages.





Testing 
 
export PSTHOME=~/Githubz/hiperseis
bash seismic/traveltime/test_sort_rays.sh 
