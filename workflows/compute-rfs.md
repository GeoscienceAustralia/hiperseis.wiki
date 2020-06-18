# Compute Receiver Functions (RFs)

## Generating RFs from event seismograms

Workflow diagram:
![Compute RFs](../images/HiPerSeis_Workflows_Compute_RFs.png "Compute RFs")

## Labelling RFs with quality metrics

Filtering RFs prior to stacking is important to obtaining useful results.
However there is no consensus on what characteristics constitute 'good' quality, and it may depend on the particulars of your dataset.
Therefore maximum flexibility around RF filtering is considered a desirable
attribute of this workflow.  Some RF quality metrics can be computationally expensive to compute. The approach used here is
to defer RF filtering to as late as possible in the processing pipeline, and compute them only once.

Therefore computation of RF quality metrics is performed as a distinct step, one which simply reads all the RFs and saves a copy of them labelled with additional quality metrics in the `stats` field of the individual seismic traces.

See next section for schematic diagram of quality labelling and RF reporting working together.

## Generating RF report

The file with quality labelling should be used for the generation of the RF report file. The file is produced as a PDF file.
H-k stacking is done as an intrinsic part of the RF reporting script, since it is cheap and fast to run.

RF quality labelling and bulk reporting:
![RF reporting](../images/HiPerSeis_Workflow_RF_qual_reporting.png "RF reporting")
