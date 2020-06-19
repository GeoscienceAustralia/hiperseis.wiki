# Seismic Structure Workflows

For Receiver Function module code documentation, see module-specific [README](https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/receiver_fn/README.md) file.

## Overview

A workflow consists of a series of scripts applied sequentially to go from source data to a report or visualization.
All the seismic structure workflows here start with a collection of extracted event seismograms,
as show in the schematic overview of data sources and processing workflows here:
![Workflow overview](/images/HiPerSeis_Workflows_Overview.png "Workflow overview")

Test

[[/images/h5py_pyasdf_dependency_diagram.png |Libraries and Packages Relationship]]

## Source data

For more accurate results, run [GPS clock analysis](gps-clock-analysis) and ensure corrections are stored in source dataset stationxml prior to  running these workflow.

Note that processes under the "Checking event waveforms" below may feed back into the root data sources, requiring re-extraction of event waveforms.

## Extracting event waveforms

RF workflows start with a dataset of seismograms time windowed about the arrival time of teleseismic events for a defined set of receiving stations.
The [`extract_event_traces.py`][1] script performs the extraction process illustrated here:
![Extract event traces](HiPerSeis_Workflows_Extract_event_traces.png "Extract event traces")

Suggested future feature:
- [ ] Update extraction script to apply GPS clock corrections.

## Checking event waveforms

Run script to check station orientations.  A separate process is required to feed the result of
orientation corrections back into the source stationxml files. It is suggested that orientation
corrections be manually vetted prior to applying to station inventory.
The script for doing this is [`analyze_station_orientations.py`][2]:
![Analyze station orientations](../images/HiPerSeis_Workflow_Analyze_orientations.png "Analyze station orientations")

## Visualizing event waveforms

It is highly recommended to take the time to visually check your seismograms in detail. Such a visual approach
can readily reveal problems or unexpected features of waveforms that may need to be taken into account during
preprocessing and filtering. The recommended script for this task is [`plot_network_event_dataset.py`][3]:
![Visualize seismograms](../images/HiPerSeis_Workflows_Visualize_event_traces.png "Visualize seismograms")

## Validating workflows

Apply the workflows linked below to [synthetic waveforms](synthetics) where the input earth model is known.

## Analytical Workflows

Based on event dataset, the following workflows can be applied.

### Receiver function workflows

- [Compute RFs](compute-rfs)
- [CCP stacking](ccp-stacking)

### Other

- [Wavefield decomposition](wavefield-decomposition) (experimental)

## Future work

Use picks to determine onset (arrival) time of signals from known teleseismic events, rather than using theoretical arrival time.

[1]: https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/extract_event_traces.py
[2]: https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/analyze_station_orientations.py
[3]: https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/plot_network_event_dataset.py
