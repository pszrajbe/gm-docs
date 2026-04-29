##### Flow Concentration Example {#t367290 .heading5}

### Flow Concentration Prediction {#flow-concentration-prediction .heading3}

When rain falls on a surface, gravity pulls the surface run-off
downhill. The water tends to follow the steepest path of descent from
one area to the next, concentrating in local lows. The **Flow
Concentration** command predicts the location of local flow
concentration and estimates the surface run-off passing through each
cell.

Begin with either a grid layer that indicates local run-off or a global
run-off value. The run-off **Source layer** can be derived from rainfall
gauging station data by using the the
**[Thiessen](thiessen-details.htm "Thiessen"){#h367457 .jumptemplate
target="_self"}**, **[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate
target="_self"}** or **[Ordinary
Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453
.jumptemplate target="_self"}** commands to extrapolate from single
stations to the entire region. Use the
[Calculator](calculator-details.htm "Calculator"){#h367433 .jumptemplate
target="_self"} to subtract infiltration, ponding, storage by
vegetation, and evaporation from the precipitation data. Finally, use
the **[Group](group-details.htm "Group"){#h367485 .jumptemplate
target="_self"}** command to slice the results into groups.

![](o367904.png){#f367904 .hgdalloutputslinkedgeomediatemplate
height="241" width="412" vspace="0" hspace="0" align="bottom"
border="0"}

The run-off values are applied to a surface model such as a DEM. Cell
values are increased incrementally as the run-off passes through them.

![](o367905.png){#f367905 .hgdalloutputslinkedgeomediatemplate
height="331" width="412" vspace="0" hspace="0" align="bottom"
border="0"}

The highest values in the **Result layer** indicate cells where large
flow has occurred; low values indicate low flow.

![](o367906.png){#f367906 .hgdalloutputslinkedgeomediatemplate
height="331" width="300" vspace="0" hspace="0" align="bottom"
border="0"}

[]{#o371490}

###### Alternate Method For Finding the Shortest Path {#t371490 .heading6}

The **[Distance/Cost](distancecost-details.htm "Distance/Cost"){#h367582
.jumptemplate target="_self"}** and
**[Buffer](buffer-details.htm "Buffer"){#h367581 .jumptemplate
target="_self"}** commands can both be used to determine the shortest
and/or cheapest route between a destination and any number of points.
The **Flow Concentration** command can also be applied to this problem.
It will usually return an different route than the other two commands
because the algorithm it uses to move over a surface is slightly
different.

Begin with either the **Distance/Cost** command or the **Buffer**
command. Measure **Distance/cost** over a Digital Elevation Model (DEM);
include cost layers and network layers if required. Cost layers
incorporate the cost of crossing rough terrain, steep gradients, and
water.

![](o367907.png){#f367907 .hgdalloutputslinkedgeomediatemplate
height="283" width="337" vspace="0" hspace="0" align="bottom"
border="0"}

Execute either the **Distance/Cost** command or the **Buffer** command
with the desired options. Specify the destination location layer as the
**Source layer** to measure distance/cost from the location of the
destination. Return **Distance/cost**. This, in effect, puts the
destination at the bottom of a distance/cost well.

In the layer below, dark tones are more proximal to the destination and
light tones more distal. The destination is near the bottom right of the
[Study Area](glossary.htm#o369008 "Study Area"){#h370776 .jumptemplate
target="_self"}.

![](o367908.png){#f367908 .hgdalloutputslinkedgeomediatemplate
height="286" width="229" vspace="0" hspace="0" align="bottom"
border="0"}

Next, using **Flow Concentration**, the distance from destination layer
can be used to find the shortest path from any other cell in the Study
Area to the destination. In the example below, the starting point is
near the top left corner of the Study Area. A grid layer with a single
point is specified as the **Source layer** for the starting point
location. The \"Distance From Destination\" grid layer is specified as
the **Surface layer**. The value of the starting point cell is carried
over the distance from destination surface. The path is defined as the
steepest cell-by-cell \"downhill\" descent from the starting point to
the destination point. If there is a tie for steepest descent out of any
cell, the path bifurcates.

![](o367909.png){#f367909 .hgdalloutputslinkedgeomediatemplate
height="287" width="230" vspace="0" hspace="0" align="bottom"
border="0"}

[Flow
Concentration](flowconcentration-details.htm "Flow Concentration"){#h367584
.jumptemplate target="_self"}
