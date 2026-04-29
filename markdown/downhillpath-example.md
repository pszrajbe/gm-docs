##### Downhill Path Example {#t367281 .heading5}

Begin with a Digital Elevation Model (DEM) or other continuous surface
grid layer. For hydrological analysis, use a depressionless DEM created
with the **[Fill
Depressions](filldepressions-details.htm "Fill Depressions"){#h367576
.jumptemplate target="_self"}** command, or
[hand-edit](editwindow-details.htm "Edit"){#h367599 .jumptemplate
target="_self"} the DEM to remove anomalous values identified using the
**Ambiguous regions** option.

![](o367889.png){#f367889 .hgdalloutputslinkedgeomediatemplate
height="290" width="460" vspace="0" hspace="0" align="bottom"
border="0"}

The grid layer below demonstrates the result of running the **Downhill
Path** command with the **Hydrological flow** option on a depressionless
DEM. Note that the cell values are restricted to cardinal direction
values. The legend text was added by hand in the [Edit
Window](editwindow-details.htm "Edit"){#h367599_2 .jumptemplate
target="_self"}. This layer is suitable for use in hydrological
modeling.

![](o367890.png){#f367890 .hgdalloutputslinkedgeomediatemplate
height="266" width="510" vspace="0" hspace="0" align="bottom"
border="0"}

The Grid Analysis [Edit
Window](editwindow-details.htm "Edit"){#h367599_3 .jumptemplate
target="_self"} has two ways of displaying grid layers containing path
information. **Path Direction Arrows** toggles the display of path
direction arrows. These arrows show the direction of the steepest
downhill path out of a grid cell.

At all magnifications, the **Query Raster Values** tool can be used with
**Path Direction Arrows** to reveal a five-by-five window of path
direction arrows.

![](o367891.png){#f367891 .hgdalloutputslinkedgeomediatemplate
height="227" width="224" vspace="0" hspace="0" align="bottom"
border="0"}

At zoom levels 1:16 and 1:32, path direction arrows are displayed for
the entire layer.

![](o367892.png){#f367892 .hgdalloutputslinkedgeomediatemplate
height="357" width="365" vspace="0" hspace="0" align="bottom"
border="0"}

[Downhill Path](downhillpath-details.htm "Downhill Path"){#h367583
.jumptemplate target="_self"}

[Downhill Path
Troubleshooting](downhillpath-errors.htm "Downhill Path Troubleshooting"){#h367888
.jumptemplate target="_self"}

####  {#section .heading4}
