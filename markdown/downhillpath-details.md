#### Downhill Path {#t367279 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Downhill Path.**

The **Downhill Path** command is part of a suite of operations used for
hydrological analysis. It produces a grid layer of downhill path
directions, in which the value of each cell represents the direction of
the steepest downhill path.

### Inputs {#inputs .heading3}

**Downhill Path** uses as a **Source layer** a continuous surface grid
layer. Typically, this is either a
[depressionless](filldepressions-details.htm "Fill Depressions"){#h367576
.jumptemplate target="_self"} (hydrologically-corrected) Digital
Elevation Model ([DEM](glossary.htm#o368989 "DEM"){#h370984
.jumptemplate target="_self"}), or a standard DEM.

When **Downhill Path** is used as part of a sequence of commands to
identify drainage networks and watersheds, the **[Fill
Depressions](filldepressions-details.htm "Fill Depressions"){#h367576_2
.jumptemplate target="_self"}** command must be used to create a
depressionless DEM for the **Source layer**. Otherwise, the **[Fill
Pits](fillpits-details.htm "Fill Pits"){#h367886 .jumptemplate
target="_self"}** command can be used to produce an input layer from
which single-cell anomalies have been removed.

### Results {#results .heading3}

When run on a depressionless DEM, **Downhill Path** returns one of nine
values for each cell: 0=No Flow, 1=E, 2=SE, 4=S, 8=SW, 16=W, 32=NW,
64=N, and 128=NE (the cardinal flow directions).

![](o367884.png){#f367884 .hgdalloutputslinkedgeomediatemplate
height="163" width="150" vspace="0" hspace="0" align="bottom"
border="0"}

For cells adjacent to the grid layer edge or to VOID areas, if the
largest drop in elevation is greater than or equal to zero and occurs at
only one neighbor, flow direction is assigned towards that neighbor. If
these conditions are not met, cells adjacent to the grid layer edge or
to VOID areas are assigned a flow direction off the grid layer or into
the VOID area.

When **Downhill Path** is run on a DEM that has not been corrected to
remove one-cell sinks, multiple flow directions may be encountered. The
**Flow direction** option encodes these results additively. For example,
if flow can occur both eastward (1) and northward (64), the resulting
cell is encoded with the value 65 (1+64). However, running **Downhill
Path** on an uncorrected DEM may lead to a **Result layer** unsuitable
for hydrological modeling.

By default, the command returns a layer depicting the steepest downhill
path. However, an optional result is to return **Ambiguous regions**.
Ambiguous regions are adjacent cells that flow into one another, or
cells with multiple flow paths. When this option is chosen, ambiguous
regions in the Result layer are cells with value \"0;\" all other cells
have value VOID. The **Ambiguous regions** option can identify locations
to be reviewed for data errors. The grid can then be used to modify any
anomalous cell values in the DEM.

### Details {#details .heading3}

There are two different algorithms available with the **Downhill Path**
command: **Flow direction** and **Hydrological flow**. Both algorithms
have an options to remove single-cell data anomalies in the **Source
layer** by choosing **Remove single cell pits\...** This option is
equivalent to running the [Fill
Pits](fillpits-details.htm "Fill Pits"){#h367886_2 .jumptemplate
target="_self"} operation and using those results as input to **Downhill
Path**.

The **Flow direction** algorithm is best suited to modeling land slides,
sheet flow, gas flow, and high-viscosity flow. When **Allow sliding over
flat areas is chosen**, the flow direction over flat areas is
determined. Otherwise, flow is assumed to stop when a flat area is
encountered. Either **Downhill** or **Uphill** movement over a surface
can be modeled. This algorithm identifies multiple paths and allows a
**Grade tolerance** to restrict movement.

The **Hydrological flow** algorithm is used to model hydrological
behavior. This option creates a hydrological flow model suitable for
input to the **[Downhill
Accumulation](downhillaccumulation-details.htm "Downhill Accumulation"){#h367758
.jumptemplate target="_self"}**,
**[Segmentation](segmentation-details.htm "Segmentation"){#h367763
.jumptemplate target="_self"}**, and **[Sub-Basin
Delineation](subbasindelineation-details.htm "Sub-Basin Delineation"){#h367759
.jumptemplate target="_self"}** commands.

[Downhill Path
Example](downhillpath-example.htm "Downhill Path Example"){#h367887
.jumptemplate target="_self"}

[Downhill Path
Troubleshooting](downhillpath-errors.htm "Downhill Path Troubleshooting"){#h367888
.jumptemplate target="_self"}
