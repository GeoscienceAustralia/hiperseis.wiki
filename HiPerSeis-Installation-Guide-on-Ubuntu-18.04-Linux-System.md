This guide describes how to install and set up HiPerSeis in a Ubuntu-18.04 Linux Desktop.

There are different ways to setup a development environment for a Python package. Here we recommend to use Python-3 virtual environments.

Firstly,make a directory where you would like to store your Python-3 virtual environments.

For example, make a directory Py3Venvs in your homedir:

> mkdir ~/Py3Venvs

Then,create a virtual environment

> python3 -m venv ~/Py3Venvs/hiperseis

After the above command has completed, you can begin to use the environment by running the following command: 

> source ~/Py3Venvs/hiperseis/bin/activate

To make sure that you are in the right virtual environment, check the outputs of the following commands

> which python

> python -V

> which pip

And you can see that there are very few packages available at the beginning.

> pip list

Now,obtain the source code by cloning the HiPerSeis repository

> git clone https://github.com/GeoscienceAustralia/hiperseis.git

> cd hiperseis

> git submodule init

> git submodule update



## Setup the package ellip-corr

See https://github.com/GeoscienceAustralia/ellip-corr 

> pip install numpy

> export ELLIPCORR=~/Githubz/hiperseis/ellip-corr

> python setup.py install

> python setup.py test

Install the HiPerSeis

pip install -e .[dev]

This may take a few minutes to complete as it needs to download and install a lot of dependency packages.

When the installation is completed, check to see you have many new python packages installed in the virtual environment.
And then run some test scripts. For example
 
> export PSTHOME=~/Githubz/hiperseis

> bash seismic/traveltime/test_sort_rays.sh 
