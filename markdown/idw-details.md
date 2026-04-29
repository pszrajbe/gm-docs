#### IDW {#t367097 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Interpolation \>
IDW.**

The **IDW** command is an
[interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} function that uses an Inverse Distance
Weighting (IDW) algorithm to create a continuous data set from data that
is incomplete. It computes values for VOID cells, based on the values of
neighboring non-VOID cells.

For very sparse point data such as spot heights, geological surveys,
clustered data, and random points, use the **[Ordinary
Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453
.jumptemplate target="_self"}** command to interpolate a continuous data
set.

### Inputs {#inputs .heading3}

**IDW** uses a **Source layer** of incomplete data. **IDW** works best
with either non-sparse data, sparse but regular data, such as a grid of
x,y,z values, or continuous data with gaps, such as remotely sensed data
with gaps. The optional **Mask** layer should contain non-VOID values in
those cells where values are to be interpolated.

### Results {#results .heading3}

**IDW** generates a **Result layer** of continuous data values. **IDW**
is frequently applied to contour data or ridge-and-channel data to
generate a DEM (Digital Elevation Model).

### Details {#details .heading3}

The **IDW** command uses a two-pass approach to data interpolation to
speed up the process. A coarse grid of cells (every 2^nd^ or 3^rd^ or
n^th^ cell, whatever is specified by the **First pass grid spacing**
option) is interpolated on the first pass. The second pass takes the
resulting coarse grid and interpolates the remaining cells.

Specify a **First pass grid spacing** of 2 to 10 to increase the speed
of the interpolation. The higher the spacing number, the faster the
command; however, increasing the spacing value reduces accuracy.

The **[Output
precision](outputprecision.htm "Output Precision"){#h367534
.jumptemplate target="_self"}** option specifies the precision and units
of the interpolated values. Specify five meters to interpolate values to
the nearest five meters; specify 0.01 meters or one centimeter to
interpolate values to the nearest centimeter. If the data values being
interpolated are measured in units other than those available in the
drop-down list, specify **None**.

The **Search radius** option defines the interpolation neighborhood. The
larger this value, the longer the processing time.

Two **Weighting methods** are available for calculating unknown values
based on known values: **Inverse** and **Inverse Square**. Each
neighboring non-VOID cell contributes to the interpolated value of the
target cell based on its distance from the target cell. Closer cells
contribute more than cells further away. When the **Inverse** option is
chosen, the weighting is based on the distance from the target cell. If
the **Inverse Square** option is specified, the weighting is based on
the square of the distance from the target, further reducing the
influence of more distant cells.

[Masks](glossary.htm#o369002 "Mask Layer"){#h370772 .jumptemplate
target="_self"} restrict where data interpolation will occur. Use masks
to exclude certain cells or areas from having values interpolated there.

[IDW Example](idw-example.htm "IDW Example"){#h367536 .jumptemplate
target="_self"}

[IDW Troubleshooting](idw-errors.htm "IDW Troubleshooting"){#h367537
.jumptemplate target="_self"}
