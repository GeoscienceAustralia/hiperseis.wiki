# Point Dataset Blending and Plotting

This section deals with the issue of handling multiple, disjointed spatial datasets in such a way that they can be combined into a single, plottable dataset.

The source data format for the datasets in question is assumed to be unknown or arbitrary, and the user takes responsibility for any bespoke code required to read and convert them into a **standard point data format**. Examples of such bespoke scripts can be found under this [sandbox folder](https://github.com/GeoscienceAustralia/hiperseis/tree/develop/seismic/receiver_fn/sandbox).

The "standard point data format" referred to above is the starting point for this workflow. As long as various different bespoke source data can be converted into this simple format, then this workflow can applied to combine them together into a unified dataset and plot them on common axes (assuming they have a common metric to plot). The standard point data format is a simple text file format in table layout (having rows and columns) where each column is a variable, and each row is a sample, and each sample refers to a particular (longitude, latitude) location. The first two columns need to be the (longitude, latitude) coordinates respectively, like so:
```Text
# Lon,Lat,Depth
133.035951,-19.473353,37.9
133.006100,-20.003900,45.9
132.997000,-20.486800,40.8
132.991205,-20.997177,47.3
132.989100,-21.506900,nan
133.494690,-18.994886,41.9
133.505800,-19.505400,43.7
133.501410,-20.002186,45.2
```
As shown in this example, the first row should have a header comment specifying the column names. For reference, `numpy.savetxt` applied to a 2D numpy array can readily generate this format. The value 'nan' can be used to represent floating point Not A Number.

# Blending Workflow

The purpose of this workflow is to blend multiple point datasets, each with unique measurement locations, together onto a common, uniform grid in a defined cartesian projected coordinate reference system (CRS). The method used is the weighted Gaussian method of [Kennett (2019)][1]. The default projected CRS is EPSG code 3395.

The workflow is illustrated in the following schematic:
[[/images/HiPerSeis_Workflows_Point_Data_Blending.png|Point Dataset Blending]]

The overall bounding box of the unified data in the projected CRS is determined automatically according to the union of the input datasets.
Note that even though the gridding is done on a uniform grid in the projected CRS, the results are transformed back to (longitude, latitude) for final output. This means the saves the projected CRS code from having to be saved with the output file and allows the plotting step of the workflow to use a different projected CRS if it so wishes.

# Plotting Workflow

Uses [`cartopy`](https://scitools.org.uk/cartopy/docs/latest/).

Detail TBD

[1]: http://dx.doi.org/10.1098/rspa.2019.0352