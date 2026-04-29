##### Smooth {#t367350 .heading5}

The **Smooth** command \"homogenizes\" data by examining a neighborhood
of cells to determine a local average.  The command reduces anomalous,
small-scale changes in a continuous surface grid layer, while preserving
general trends.

![](o368119.png){#f368119 .hgdalloutputslinkedgeomediatemplate
height="235" width="528" vspace="0" hspace="0" align="bottom"
border="0"}

![](o368120.png){#f368120 .hgdalloutputslinkedgeomediatemplate
height="224" width="557" vspace="0" hspace="0" align="bottom"
border="0"}

See the following topic for more information:

[Smooth](smooth-details.htm "Smooth"){#h367546 .jumptemplate
target="_self"}

### Details {#details .heading3}

**Source layer name**

Specify the source layer and where in the process chain the new layer
should be placed.  For example, if you needed to fill in some large gaps
by running a Spline interpolation and wanted to insert that step into
the process chain, you would do the following:

Given the process chain:

1.  Source Elevation Data
2.  Inverse Distance Weighting
3.  Smooth result layer
4.  Shaded result layer

You would open the **Spline** dialog box, select **Inverse Distance
Weighting** as the source layer, provide processing parameters, and
click **OK**.  The "Smooth result layer" would update its source to
point to the new Spline layer, and the Spline layer would update its
source to point to "Inverse Distance Weighting."  The resulting process
chain would look like this:

1.  Source Elevation Data
2.  Inverse Distance Weighting
3.  Spline
4.  Smooth result layer
5.  Shaded result layer

Now when you display the Shaded result layer in the GeoMedia map window,
the software will know that a Spline interpolation needs to be done and
where in the process chain to run the Spline interpolation.

**Options**

**Window size**

Type a number and select the units to define the magnitude and units of
the scanning window diameter (for a round window) or side (for a square
window).

**Window shape**

Select a round or square shape for the scanning window.

**Statistic**

Select whether to output the results of this command as the arithmetic
average or the median of the neighborhood values.  If you select
**Average**, the output value for the target cell is computed as the
arithmetic average of the cell values in the window.  If you select
**Median**, the output value for the target cell is the median of the
cell values in the window.

**Result layer name**

Type a name for the output layer or accept the default name of **Smooth
Result Layer**.
