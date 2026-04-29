#### Spline {#t367111 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Interpolation \>
Spline.**

**Spline** [interpolates](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} a continuous surface grid layer, such as a
Digital Elevation Model ([DEM](glossary.htm#o368989 "DEM"){#h370984
.jumptemplate target="_self"}), from a layer of sparse data points. The
**Spline** command is an implementation of the Completely Regularized
Spline method of surface interpolation (Mitasova and Mitas 1993:
*Interpolation by Regularized Spline with Tension: I. Theory and
Implementation*, Mathematical Geology, 25, 641-655). It is a variant of
the thin plate spline (TPS) method.

**Spline** models a thin virtual plate with a certain amount of tension,
and then fits that plate to a grid of sparse data points. The variations
in the input data values cause the thin plate to flex and warp to fit
all the points and interpolate a smooth transition between known and
unknown data points.

### Inputs {#inputs .heading3}

Spline was designed to interpolate a DEM from sparse contour data. It
works best with irregularly spaced data points that make up fewer than
20% of the cells in a map layer. To interpolate from
[rasterized](glossary.htm#o368998 "Raster"){#h369017 .jumptemplate
target="_self"} contour data, use the **[Random
Sample](random-details.htm "Random Sample"){#h367554 .jumptemplate
target="_self"}** command to reduce the number of points to one-third of
the non-VOID values in the contour layer. For example, if the contour
layer has 30,000 cells with elevation values, use the **[Random
Sample](random-details.htm "Random Sample"){#h367554_2 .jumptemplate
target="_self"}** command to select 10,000 data points.

For input data with values changing over several orders of magnitude,
run the **Spline** command on the natural logarithm of the values rather
than the original ones. Use the
[Calculator](calculator-details.htm "Calculator"){#h367433 .jumptemplate
target="_self"} to convert the data to the natural log, run the
**Spline** command on these results, then use the **EXP** function in
the **Calculator** to convert the data back to normal values.

The optional **Mask** layer should contain non-VOID values in those
cells where values are to be interpolated.

### Results {#results .heading3}

For noisy results, use the
**[Smooth](smooth-details.htm "Smooth"){#h367546 .jumptemplate
target="_self"}** command to smooth the surface. Use a **Window size**
of 7, 9, or 11 cells. Specify the **Average** option. Smoothing can also
be used to reduce the \"overshoots\" if the resulting surface should be
smooth. A small scanning window is usually sufficient for dense and
accurately-digitized contour data. For less dense or poorly-digitized
contours, use a larger smoothing window size.

The **[Fill
Depressions](filldepressions-details.htm "Fill Depressions"){#h367576
.jumptemplate target="_self"}** command may improve the results of the
surface interpolation for certain applications. Consider applying this
command to DEMs prior to performing surface analysis commands such as
**[Grade](grade-details.htm "Grade"){#h367577 .jumptemplate
target="_self"}**, **[Aspect](aspect-details.htm "Aspect"){#h367578
.jumptemplate target="_self"}**,
**[Profile](inflection_angle-details.htm "Inflection/Angle"){#h367579
.jumptemplate target="_self"}**,
**[Viewshed](viewshed-details.htm "Viewshed"){#h367580 .jumptemplate
target="_self"}**, **[Buffer](buffer-details.htm "Buffer"){#h367581
.jumptemplate target="_self"}**, and
**[Distance/Cost](distancecost-details.htm "Distance/Cost"){#h367582
.jumptemplate target="_self"}**, and hydrologic analysis commands such
as **[Downhill Path](downhillpath-details.htm "Downhill Path"){#h367583
.jumptemplate target="_self"}** and **[Flow
Concentration](flowconcentration-details.htm "Flow Concentration"){#h367584
.jumptemplate target="_self"}**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This implementation does not deal
with anisotropic data.

### Details {#details .heading3}

The **Tension** option tunes the character of the resulting surface.
Increasing the value of the tension parameter makes the model behave
like a thin plate of metal. Higher values of tension parameter reduce
the overshoots that can appear in surfaces with rapid change of
gradient. However, with tension too high, the resulting surface goes
rapidly to trend (the regional average). Use higher tension for terrain
with sharp changes in slope.

Decreasing the **Tension** parameter makes the model behave like a
flexible membrane. Use lower tension for relatively flat terrain.

The default **Tension** value of 2.0 is normalized for an average
distance of about 10 cells between data points. When the mean distance
between data points is significantly different than this, the
**Tension** value should be adjusted and can be any floating point
number greater than 0.

Selecting an appropriate **Tension** value can be an iterative process.
Start with a **Tension** value which, when multiplied by the mean number
of cells between data points, gives the value 10, and then evaluate the
resulting interpolation. For example, if the mean distance between data
points is approximately 100 cells, start with a **Tension** value of
0.1.

A **Tension** value that is too high, relative to the mean distance
between data points, produces interpolated values that tend toward the
data mean, punctuated by the known data points, which appear as spikes
and pits. A tension value that is too low, relative to the mean distance
between data points, produces interpolated values that are outside the
data range, creating peaks that are not present in the data and slopes
at the edges of the map.

The **Block Radius** parameter defines the size of a square block within
which one spline calculation is shared. A spline surface is calculated
around the center cell of the block, and used to assign data values to
all VOID cells within the block. The length of side of the block
(measured in cells) is equal to twice the Block Radius value, plus 1.
For example, the default Block Radius value of 2 defines a 5 cell by 5
cell block.

The **Overlap Radius** is the distance (measured in cells) beyond the
**Block Radius** that defines a square search window within which the
operation searches for non-VOID data values used to calculate the
spline. The operation searches outward from the center cell of the
block, and stops when it finds data points equal to the **Sufficient
points** parameter, or when it exhausts all the cells within the square
defined by the **Overlap Radius** plus **Block Radius** parameters,
whichever occurs first. Increase the window size for widely-spaced data;
decrease the window size for closely-spaced data. Increase the number of
**Sufficient points** for highly-variable data; decrease the number of
**Sufficient points** for very sparse data.

[Masks](glossary.htm#o369002 "Mask Layer"){#h370772 .jumptemplate
target="_self"} restrict where data interpolation will occur. Use masks
to isolate regions of dense data from regions of sparse data on **Source
layers**. Interpolate the different regions separately, then average
them. The masks should overlap to avoid hard breaks between the
different interpolated regions.

The [Output Precision](outputprecision.htm "Output Precision"){#h367534
.jumptemplate target="_self"} parameter specifies the magnitude and
units of the precision of the interpolation. If this parameter is set to
5m, the data values of the output layer will be calculated to the
nearest 5m. If the parameter is set to 0.001m or 1 cm, the values will
be calculated to the nearest centimetre. Available units are
millimeters, centimeters, meters, kilometers, inches, feet, and miles.
When data are not measured in any of these units, use \"None.\"

[Spline Example](spline-example.htm "Spline Example"){#h367585
.jumptemplate target="_self"}
