#### Viewshed {#t367319 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Viewshed.**

The **Viewshed** command creates a **Result layer** identifying cells
that can be \"viewed\" from specified vantage points (viewing
locations).

### Inputs {#inputs .heading3}

**Viewshed** requires a minimum of two input layers: a **Source layer**
and a **Surface layer**. Input layers can contain
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} values; the **Result layer** will contain
fixed-point values only.

The **Source layer** defines the viewing locations --- single cells
representing points, lines of cells representing roads, or polygons
representing parcels of land. Any non-VOID cell in the **Source layer**
is treated as a viewing-location cell.

The cell values in the **Surface layer** are elevations. A Digital
Elevation Model ([DEM](glossary.htm#o368989 "DEM"){#h370984
.jumptemplate target="_self"}) or other elevation layer is suitable.
VOID cells in the **Surface layer** are treated as bottomless pits.

![](o368019.png){#f368019 .hgdalloutputslinkedgeomediatemplate
height="156" width="450" vspace="0" hspace="0" align="bottom"
border="0"}

The optional **Obstruction layer** gives the height above the land
surface of viewing obstacles such as trees, hills, and buildings. The
cell values in this layer are the obstacles\' heights, in the same units
of measure used in the **Source layer**. Cells representing no obstacles
have value \"0.\" The **Viewshed** command adds the elevation values in
the **Obstruction layer** to those in the corresponding cells of the
**Surface layer** to obtain the actual height of the obstructions.

### Details {#details .heading3}

**Viewing distance** is the maximum straight-line distance to which the
viewshed will be determined. The default value is 24.0 kilometers.

**Viewing height** gives the height of the viewpoints above the terrain
surface. This value is added to the **Surface layer** values to get
total viewpoint elevation.

**Vertical exposure** is added to the minimum line of sight. The default
value is 0° (unobstructed view). 180° is straight up into the adjacent
cell, 45° is looking down at a 45° angle, and so on.

The **View bearing from:** option is used to specify the viewing
direction of the viewing cells relative to the **Source layer**\'s
azimuth. The default is the full 0° to 360° range, where 0° is north.

### Results {#results .heading3}

Cells in the **Result layer** with value \"0\" cannot be \"seen\" from
any of the viewpoints. Cells with value \"-1\" correspond to the
viewpoints. All other cells have values equal to the number of viewpoint
cells from which they can be \"seen.\"

[Viewshed Example](viewshed-example.htm "Viewshed Example"){#h368020
.jumptemplate target="_self"}

[Viewshed
Troubleshooting](viewshed-errors.htm "Viewshed Troubleshooting"){#h368021
.jumptemplate target="_self"}
