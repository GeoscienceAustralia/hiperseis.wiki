# Point Dataset Blending and Plotting

This section deals with the issue of handling multiple, disjointed spatial datasets in such a way that they can be combined into a single, plottable dataset.

The source data format for the datasets in question is assumed to be unknown or arbitrary, and the user takes responsibility for any bespoke code required to read and convert them into a **standard point data format**. Examples of such bespoke scripts can be found under this [sandbox folder](https://github.com/GeoscienceAustralia/hiperseis/tree/develop/seismic/receiver_fn/sandbox).

The "standard point data format" referred to above is the starting point for this workflow. As long as various different bespoke source data can be converted into this simple format, then this workflow can applied to combine them together into a unified dataset and plot them on common axes. The standard point data format is a simple text file format in table layout (having rows and columns) where each column is a variable, and each row is a sample, and each sample refers to a particular (longitude, latitude) location. The first two columns need to be the (longitude, latitude) coordinates respectively, like so:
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

