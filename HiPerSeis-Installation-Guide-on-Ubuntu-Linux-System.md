# Create a virtual environment

This guide describes how to install and set up HiPerSeis in a Ubuntu-18.04 Linux Desktop.

There are different ways to setup a development environment for a Python package. Here we recommend to use Python-3 virtual environments.

Firstly,make a directory where you would like to store your Python-3 virtual environments.

For example, make a directory Py3Venvs in your homedir:

> mkdir ~/Py3Venvs

Then,create a virtual environment

> python3 -m venv ~/Py3Venvs/hiperseis

After the above command has completed, you can begin to use the environment by running the following command: 

> source ~/Py3Venvs/hiperseis/bin/activate

Check the outputs of the following commands, and make sure that they will come from the virtual environment directory ~/Py3Venvs/hiperseis/bin/

> which python

> python -V

> which pip

And you can see that there are very few packages available at the beginning.

> pip list

# Obtain the HiPerSeis source code

Initial clone of the HiPerSeis repository

> git clone https://github.com/GeoscienceAustralia/hiperseis.git

> cd hiperseis

> git submodule init

> git submodule update

You will have to `git pull` from time to time to ensure the latest code is available locally in your computer.

# Setup the package ellip-corr

See https://github.com/GeoscienceAustralia/ellip-corr 

> pip install numpy

> export ELLIPCORR=~/Githubz/hiperseis/ellip-corr

> cd ellip-corr

> python setup.py install

> python setup.py test

# Install setup the HiPerSeis

First, make sure to have mpi libraries installed: `sudo apt install libopenmpi-dev openmpi*`

Then use the following command to set up hiperseis:

pip install -e .[dev]

This may take a few minutes to complete as it's going to download and install a number of dependency packages.

# Test the installation

When the installation is completed, run `pip list` to check that numerous python packages are installed in the virtual environment.

Run some test scripts `pytest tests`.

To use the module seismic.traveltime.sort_rays.py, you can do
 
> export PSTHOME=~/Githubz/hiperseis

> bash seismic/traveltime/test_sort_rays.sh 


_Note: This document has been initially tested on part of the system. More details shall be added in the future to make it a more complete and definitive._