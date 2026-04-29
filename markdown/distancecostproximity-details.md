##### Applying Distance/Cost - Proximity {#t367205 .heading5}

The **Source value** result option will return the value of the closest
source cell. Source cells are non-VOID cells in the **Source layer**.
These represent the locations of point, line, or area features.

Before using the **Distance/Cost** command with the **Source value**
option, it is best to encode each feature in the **Source layer** with a
unique value using the **[Clump](clump-details.htm "Clump"){#h367474
.jumptemplate target="_self"}** command. This will make it clear to
which source cell the result cell is closest.

[]{#o371471}

###### Measuring Distance From a Point {#t371471 .heading6}

The **Distance/Cost** command measures distance to a specified **Maximum
distance** value. If this value is set high enough, distance can be
measured to the edges of the layer from any cell in the layer. If there
is more than one source point, the distance will be measured from each
point. If the **Source value** result is specified, then the VOID cells
will be encoded with the value of the nearest source cell.

Below is a grid layer with three point sources. The points might
represent cities, objects, or a specific locations. The points act as
seeds (or nodes) from which distance is measured. The cell resolution of
the layer named SourceSeeds is 30 meters.

![](o367748.png){#f367748 .hgdalloutputslinkedgeomediatemplate
height="250" width="432" vspace="0" hspace="0" align="bottom"
border="0"}

A **Maximum distance** of 1000 meters from the spread points is
specified:

![](o367749.png){#f367749 .hgdalloutputslinkedgeomediatemplate
height="249" width="431" vspace="0" hspace="0" align="bottom"
border="0"}

In the **Result layer**, each cell that has the value VOID in the
**Source layer** is encoded with the value of the nearest non-VOID cell
in the **Source layer**. For a grid layer with a cell resolution of 30
meters, the closest cells lie at a
[Euclidean](glossary.htm#o368991 "Euclidean Distance"){#h371468
.jumptemplate target="_self"} distance of 30 meters from the spreading
seed. The next closest lie at the square root of 2 times the cell
resolution away (1.41421 x 30 m = 42 m). This command can also be
applied to lines and areas.

[Distance/Cost
Examples](distancecost-example.htm "Distance/Cost Example"){#h367737
.jumptemplate target="_self"}
