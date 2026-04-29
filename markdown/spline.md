##### Spline {#t367349 .heading5}

The **Spline** command interpolates a continuous surface grid layer,
such as a Digital Elevation Model (DEM), from a layer of sparse data
points.

Spline models a thin virtual plate with a certain amount of tension, and
then fits that plate to a grid of sparse data points. The variations in
the input data values cause the thin plate to flex and warp to fit all
the points and interpolate a smooth transition between known and unknown
data points.

![](o368118.png){#f368118 .hgdalloutputslinkedgeomediatemplate
height="241" width="584" vspace="0" hspace="0" align="bottom"
border="0"}

**See the following topics for more information:**

[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}

[Interpolation](interpolation_explained.htm "Interpolation"){#h368117
.jumptemplate target="_self"}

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

**Tension**

The Tension option tunes the character of the resulting surface.
Increasing the value of the tension parameter makes the model behave
like a thin plate of metal. Higher values of tension parameter reduce
the overshoots that can appear in surfaces with rapid change of
gradient. However, with tension too high, the resulting surface goes
rapidly to trend (the regional average). Use higher tension for terrain
with sharp changes in slope.

Decreasing the Tension parameter makes the model behave like a flexible
membrane. Use lower tension for relatively flat terrain.

The default Tension value of 2.0 is normalized for an average distance
of about 10 cells between data points. When the mean distance between
data points is significantly different than this, the Tension value
should be adjusted and can be any floating point number greater than 0.

Selecting an appropriate Tension value can be an iterative process.
Start with a Tension value which, when multiplied by the mean number of
cells between data points, gives the value 10, and then evaluate the
resulting interpolation. For example, if the mean distance between data
points is approximately 100 cells, start with a Tension value of 0.1.

A Tension value that is too high, relative to the mean distance between
data points, produces interpolated values that tend toward the data
mean, punctuated by the known data points, which appear as spikes and
pits. A tension value that is too low, relative to the mean distance
between data points, produces interpolated values that are outside the
data range, creating peaks that are not present in the data and slopes
at the edges of the map.

**Sufficient samples**

The number of non-VOID values inside the **Block Radius** plus **Overlap
Radius** window that is sufficient to calculate the Spline equation. The
command searches the window until the **Samples** number of data points
are found. When the window contains fewer than the **Samples** number of
non-VOID values, the Spline is computed using the lesser number of input
values.

**Block radius**

The Block Radius parameter defines the size of a square block within
which one spline calculation is shared. A spline surface is calculated
around the center cell of the block, and used to assign data values to
all VOID cells within the block. The length of side of the block
(measured in cells) is equal to twice the Block Radius value, plus 1.
For example, the default Block Radius value of 2 defines a 5 cell by 5
cell block.

**Overlap radius**

The Overlap Radius is the distance (measured in cells) beyond the
**Block Radius** that defines a square search window within which the
operation searches for non-VOID data values used to calculate the
spline. The operation searches outward from the center cell of the
block, and stops when it finds data points equal to the **Samples**
parameter, or when it exhausts all the cells within the square defined
by the **Overlap Radius** plus **Block Radius** parameters, whichever
occurs first. Increase the window size for widely-spaced data; decrease
the window size for closely-spaced data. Increase the number of
**Samples** for highly variable data; decrease the number of **Samples**
for very sparse data.

**Result layer name**

Type a name for the output layer or accept the default name of **Spline
Result Layer**.
