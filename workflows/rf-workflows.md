# Receiver Function Workflows

See module-specific [README](https://github.com/GeoscienceAustralia/hiperseis/seismic/receiver_fn/README.md) file.

## Overview

A workflow consists of a series of scripts applied sequentially to go from source data to a report or visualization.

## Source data

First run [GPS clock analysis](https://github.com/GeoscienceAustralia/hiperseis/wiki/workflows/gps-clock-analysis) and ensure corrections are stored in source dataset stationxml.

## Extracting event waveforms

blah

TODO: Update extraction script to apply GPS clock corrections.

## Checking event waveforms

Run script to check station orientations.

## Validating workflows

Apply the workflows linked below to [synthetic waveforms](https://github.com/GeoscienceAustralia/hiperseis/wiki/workflows/synthetics) where the input earth model is known.

## Workflows

Based on event dataset, the following workflows can be applied.

* [Compute RFs](https://github.com/GeoscienceAustralia/hiperseis/wiki/workflows/compute-rfs)
* [CCP stacking](https://github.com/GeoscienceAustralia/hiperseis/wiki/workflows/ccp-stacking)
* [Wavefield decomposition](https://github.com/GeoscienceAustralia/hiperseis/wiki/workflows/wavefield-decomposition) (experimental)

## Future work

Use picks to determine onset (arrival) time of signals from known teleseismic events, rather than using theoretical arrival time.
