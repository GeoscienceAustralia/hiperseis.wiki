# Common Conversion Point (CCP) Stacking

CCP stacking runs off an RF dataset with quality metric labels applied. Such input file is produced
by the [Compute RFs workflow](compute-rfs.md). For producing CCP stacking,
additional information is supplied to script [`plot_ccp_batch.py`][1] as shown below.

- Transects file containing a network code on the first line, followed by a series of station code
  pairs which indicate directed seismic profiles to be plotted. For example, for network 7X a text file containing a set of profile lines
  looks like this:

  ```Text
  7X
  MA51,MA11
  MA62,MA12
  MA63,MA13
  MA64,MA14
  MA65,MB11
  MB62,MB12
  MB63,MB13
  MB64,MB34
  MA11,MB13
  MA21,MB22
  MA31,MB34
  MA41,MB44
  MA51,MB54
  MA62,MB64
  ```

  The actual choice of profile lines is up to the user.

- Path to the definition file for construction [`FederatedASDFDataSet`][2]. This is required for converting network and station codes into actual latitude/longitude coordinates.

The workflow schematic is shown here:
![CCP stacking](../images/HiPerSeis_Workflow_CCP_stacking.png "CCP stacking")

[1]: https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/receiver_fn/plot_ccp_batch.py
[2]: https://github.com/GeoscienceAustralia/hiperseis/blob/develop/seismic/ASDFdatabase/FederatedASDFDataSet.py
