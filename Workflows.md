# Workflows

The following seismic workflows are designed to perform scalable processing over network or continental scale seismic datasets.

* [Seismic structure workflows](workflows/seismic-structure.md)

* [Inversion workflows](workflows/inversion.md)

* [Inventory management workflows](workflows/inventory-management.md)

* [GPS Clock analysis workflows](workflows/gps-clock-analysis.md)

* [Synthetic waveforms](workflows/synthetics.md)

* [Point dataset blending and plotting](workflows/point-datasets.md)

The workflows linked here are the main, top level entry points for each type of processing. Various other
bespoke workflows can be created by using the under-the-hood functions and modules utilized
within these workflows. Function and module level documentation is available with the
[HiPerSeis library documentation][1].

See general [HiPerSeis wiki](Home.md) for setting up of the working Python environment in which theses workflows are intended to run.
Please note that the *workflows are particularly sensitive to the setup of HDF5 library and Python `h5py` package*. This is especially true if one intends to use MPI together with HDF5 I/O.

[1]: https://hiperseis.readthedocs.io/en/develop/
