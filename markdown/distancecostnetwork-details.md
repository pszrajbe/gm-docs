##### Applying Distance/Cost - Networks {#t367204 .heading5}

Distance measurement through a network can be used to restrict movement
from the Source locations to specific directions. The direction of
movement of the **Distance/Cost** command, either into or out of a cell,
is controlled by the cell values of the **Into network layer** and/or
the **Out of network layer**. To control the movement both into and out
of cells, specify both an **Into network layer** and an **Out of network
layer**.

Directions are encoded using values based on powers of 2, where 1=E,
2=SE, 4=S, 8=SW, 16=W, 32=NW, 64=N, and 128=NE. This directional scheme
is additive. For example, movement along a cell representing a segment
of road running east-west is permitted in both these directions, but not
any others. This road segment cell would be encoded with the value
1+16=17.

![](o367731.png){#f367731 .hgdalloutputslinkedgeomediatemplate
height="167" width="161" vspace="0" hspace="0" align="bottom"
border="0"}

The **Into network layer** controls the direction of movement into a
cell. A value of 64 means that movement can only come into the cell from
the north.

The **Out of network layer** controls the direction of movement out of a
cell. A value of 16 means that movement can only come out of the cell to
the west.

Examples of **Into** and **Out of network layers** include roads,
rivers, trails, slopes, flow directions, wind directions, current
directions and rail lines.

Including an **Into network layer** and/or an **Out of network layer**
in a cheapest route analysis will restrict the path of the cost
measurement. This means that only the network cells require a cost value
in the cost layer. An extreme value is not required to restrict the
movement to the network cells.

[Distance/Cost -
Examples](distancecost-example.htm "Distance/Cost Example"){#h367737
.jumptemplate target="_self"}

[]{#o371469}

###### Measuring the Length of a River Network {#t371469 .heading6}

To measure the length of a network such as a river system, at least two
grid layers are required: a **Source layer** with a single non-VOID cell
at the mouth of the river network, and an **Out of network layer** of
the river system with the flow direction reversed by the **[Reverse
Path](reversepath-details.htm "Reverse Path"){#h367747 .jumptemplate
target="_self"}** command.
**[Surface](distancecostsurface-details.htm "Applying Distance/Cost - Surface"){#h367733
.jumptemplate target="_self"}** and
**[Cost](distancecostcosts-details.htm "Applying Distance/Cost - Costs"){#h367734
.jumptemplate target="_self"}** layers can also be included in the
analysis.

The **Distance/Cost** command works by moving through the grid of cells,
incrementally increasing the distance with each move away from the
source cell. The new distance value is assigned to the next cell. The
distance is determined by the length of each cell.

To improve the accuracy of the results, a Digital Elevation Mode
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}) can be specified by the **Surface layer** option to
include the vertical component in the distance calculation.

Alternatively, instead of measuring the distance of the network, the
cost of traversing the network can be calculated by including a cost
layer using the **With cost** option. Each cost cell can be assigned a
resistance value based upon the strength of current, water depth, amount
of weeds, presence of rapids, and so on.

[]{#o371470}

###### Finding the Cheapest Route With Directional Restrictions {#t371470 .heading6}

The **Distance/Cost** command can be used to [measure travel
cost](distancecostcosts-details.htm "Applying Distance/Cost - Costs"){#h367734_2
.jumptemplate target="_self"}. A constant value can be specified if the
cost of moving from one cell to the next remains the same over the
entire grid layer (e.g., a rental car company\'s cost per mile of
travel). If the cost is variable, then construct a grid layer that
specifies the cost of moving from one cell to the next. Costs can be
surface roughness, traffic volume, steepness, fuel cost, time, or other
impediments to travel.
