# Workflows

The following seismic workflows are designed to perform scalable processing over network or continental scale seismic datasets.

* [Receiver function workflows](workflows/rf-workflows.md)

* [Inventory management workflows](workflows/inventory-management.md)

* [GPS Clock analysis workflows](workflows/gps-clock-analysis.md)

* [Synthetic waveforms](workflows/synthetics.md)

See general [HiPerSeis documentation](Home.md) for setting up of the working Python environment in which theses workflows are intended to run.
Please note that the *workflows are particularly sensitive to the setup of HDF5 library and Python `h5py` package*. This is especially true if one intends to use MPI together with HDF5 I/O.
