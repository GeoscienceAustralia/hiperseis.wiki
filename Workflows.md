# Workflows

The following seismic workflows are designed to perform scalable processing over network or continental scale seismic datasets.

* [Receiver function workflows](https://github.com/GeoscienceAustralia/hiperseis/wiki/workflows/rf-workflows)

* [Inventory management workflows](https://github.com/GeoscienceAustralia/hiperseis/wiki/workflows/inventory-management)

* [GPS Clock analysis workflows](https://github.com/GeoscienceAustralia/hiperseis/wiki/workflows/gps-clock-analysis)

* [Synthetic waveforms](https://github.com/GeoscienceAustralia/hiperseis/wiki/workflows/synthetics)

See general [HiPerSeis documentation](https://github.com/GeoscienceAustralia/hiperseis/wiki) for setting up of the working Python environment in which theses workflows are intended to run.
Please note that the *workflows are particularly sensitive to the setup of HDF5 library and Python `h5py` package*. This is especially true if one intends to use MPI together with HDF5 I/O.
