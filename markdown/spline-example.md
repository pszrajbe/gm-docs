##### Spline Example {#t367419 .heading5}

### Interpolate a Continuous Surface from Sparse Elevation Points {#interpolate-a-continuous-surface-from-sparse-elevation-points .heading3}

Elevation data is commonly available as
[vector](glossary.htm#o369012 "Vector"){#h371005 .jumptemplate
target="_self"} contours. This information can be used to generate a
continuous grid elevation surface such as a Digital Elevation Model
(DEM). Use the **[Rasterize Legend
Entry](rasterizelegendentry-details.htm "Rasterize Legend Entries"){#h367432
.jumptemplate target="_self"}** command to rasterize the contour data.

Reduce the number of data points and break up the continuous contours
with the **[Random Sample](random-details.htm "Random Sample"){#h367554
.jumptemplate target="_self"}** command. If the contours are not
reduced, too many redundant points will be used in the interpolation
process, which will lead to \"terracing\" in the **Result layer**.
Choose approximately one-third of the non-VOID cells in the continuous
contour layer.

![](o368334.png){#f368334 .hgdalloutputslinkedgeomediatemplate
height="283" width="350" vspace="0" hspace="0" align="bottom"
border="0"}

Each reduced contour will comprise grid cells representing the average
elevation at the cell location. The non-data background value is VOID.

![](o368335.png){#f368335 .hgdalloutputslinkedgeomediatemplate
height="287" width="360" vspace="0" hspace="0" align="bottom"
border="0"}

It is best to use the **Spline** command with the default options until
sufficient familiarity with the command has been acquired.

![](o368336.png){#f368336 .hgdalloutputslinkedgeomediatemplate
height="282" width="350" vspace="0" hspace="0" align="bottom"
border="0"}

The **Spline** command interpolates values for all of the VOID and
non-VOID cells in the **Source layer** to produce a continuous data
layer.

![](o368337.png){#f368337 .hgdalloutputslinkedgeomediatemplate
height="328" width="410" vspace="0" hspace="0" align="bottom"
border="0"}

Use the **[Local Scan](localscan-details.htm "Local Scan"){#h367603
.jumptemplate target="_self"}** command with the **Average** option to
smooth the results of **Spline**. A 7-, 9-, or 11-cell scanning window
works best unless the data is highly variable.

If the DEM is intended for use in hydrological modeling, use the **[Fill
Depressions](filldepressions-details.htm "Fill Depressions"){#h367576
.jumptemplate target="_self"}** command for a final clean-up of the
surface layer.

[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}
