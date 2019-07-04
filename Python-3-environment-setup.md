# Python 3 setup

## General platform

TBD - this section describes setup in an environment where you need to install/build all 3rd party components yourself.

## NCI

This section describes setup on the Australian [National Computational Infrastructure (NCI)](https://nci.org.au) facilities. NCI has two primary high end computational resource platforms - [Raijin](https://nci.org.au/systems-services/peak-system/raijin/) for batch HPC computation, and [VDI](https://nci.org.au/services/vdi/) for interactive development and analysis. Below are documented the setup steps for Python 3 on each of these platforms.

### VDI

TBD

### Raijin

Initial setup of Python 3 virtual environment:

Start from a fresh login on raijin.nci.org.au

1. In home directory, `mkdir venv` if this folder does not yet exist.
2. `module purge`
3. `module load python3/3.6.2`
4. `python3 -m venv venv/py3.6.2`

