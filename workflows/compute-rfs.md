# Compute Receiver Functions (RFs)

The RF workflow consists of:

- Computing RFs
- Quality labelling and reporting

In addition to documentation below, see module level [README](https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/receiver_fn/README.md) file.

## Generating RFs from event seismograms

RFs are computed by taking event seismograms and job configuration parameters and running them through
the [`generate_rf.py`][1] script:
![Compute RFs](../images/HiPerSeis_Workflows_Compute_RFs.png "Compute RFs")

This produces a new HDF5 file containing 3-component RFs (ZRT or LQT, depending on the user setting).
This RF HDF5 file is then ingested into subsequent workflows below.

## Labelling RFs with quality metrics

Filtering RFs prior to stacking is important to obtaining useful results.
However there is no consensus on what characteristics constitute 'good' quality, and it may depend on the particulars of your dataset.
Therefore maximum flexibility around RF filtering is considered a desirable
attribute of this workflow.  Considering that some RF quality metrics can be computationally expensive to compute,
the approach used here is to defer RF quality filtering to as late as possible in the processing
pipeline, and to compute said quality metrics only once per RF.

Therefore computation of RF quality metrics is performed as a distinct step. This is performed by the
[`rf_quality_filter.py`][2] script shown as the top left to right process flow in the following schematic,
up to 'RFs quality labelled':
![RF reporting](../images/HiPerSeis_Workflow_RF_qual_reporting.png "RF reporting")

The quality labelling script simply reads all the RFs and saves a copy of them labelled with additional
quality metrics in the `stats` field of the individual seismic traces.

## Report generation and *H-k* stacking

The file with RF quality labelling is ingested into the [`bulk_rf_report.py`][3] script to produce
the RF report file in PDF format, as shown in the schematic above.
*H-k* stacking is performed as an intrinsic part of the RF reporting script, since it is cheap and fast to run,
and deferring computation of the *H-k* stack until reporting time allows for more readily customizable weighting parameters.

[1]: https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/receiver_fn/generate_rf.py
[2]: https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/receiver_fn/rf_quality_filter.py
[3]: https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/receiver_fn/bulk_rf_report.py
