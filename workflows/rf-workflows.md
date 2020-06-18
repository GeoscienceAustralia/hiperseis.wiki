# Receiver Function Workflows

See module-specific [README](https://github.com/GeoscienceAustralia/hiperseis/seismic/receiver_fn/README.md) file.

## Overview

A workflow consists of a series of scripts applied sequentially to go from source data to a report or visualization.

Schematic overview of data sources and processing workflows:
![Workflow overview](../images/HiPerSeis_Workflows_Overview.png "Workflow overview")

## Source data

First run [GPS clock analysis](gps-clock-analysis.md) and ensure corrections are stored in source dataset stationxml.

## Extracting event waveforms

RF workflows start with a dataset of seismograms time windowed about the arrival time of teleseismic events for a defined set of receiving stations.
![Extract event traces](../images/HiPerSeis_Workflows_Extract_event_traces.png "Extract event traces")

Suggested future feature:
- [ ] Update extraction script to apply GPS clock corrections.

## Checking event waveforms

Run script to check station orientations.

## Validating workflows

Apply the workflows linked below to [synthetic waveforms](synthetics.md) where the input earth model is known.

## Workflows

Based on event dataset, the following workflows can be applied.

* [Compute RFs](compute-rfs.md)
* [CCP stacking](ccp-stacking.md)
* [Wavefield decomposition](wavefield-decomposition.md) (experimental)

## Future work

Use picks to determine onset (arrival) time of signals from known teleseismic events, rather than using theoretical arrival time.
