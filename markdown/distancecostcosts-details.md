##### Applying Distance/Cost - Costs {#t367202 .heading5}

Cost is used in place of distance to represent the cost of moving from
one cell to the next. Costs are cumulative from one cell to the next.
Use the **With cost** options to specify either a cost grid layer or a
constant cost value. The values in the grid layer or constant cost
identify the cost associated with moving to a particular cell from an
adjacent cell.

If a value is specified instead of a cost grid layer, then the cost of
moving from one cell to another is that value. The cost of moving from
one cell to another also takes into account vertical and diagonal
distances if elevation data is supplied. The cost is multiplied by
approximately 1.41421\... (that is, the square root of 2) for diagonal
cells and will be multiplied by an additional factor if elevation data
are supplied.

If a value is specified, that value is used as the cost associated with
moving one cell width. If a grid layer is specified, the cost of moving
into a cell is determined by the value of that cell in the cost grid
layer.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Avoid the inclusion of cells with
a value of \"VOID\" in the **With cost** grid layer; the command\'s
algorithm assumes a value of \"1\" for such cells, which may skew the
results.

Using the **With cost** option in the **Distance/Cost** command
increases the accumulated cost incrementally with each move away from
the source cells. The new cost value is assigned to the next cell.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The units of **Cost** are the same
as those specified by the **Maximum distance** parameter. In most cases,
units of **None** will be specified for **Maximum distance**.

[]{#o371460}

###### Finding the Shortest Path {#t371460 .heading6}

To determine the shortest path with cost, at least three grid layers are
required: a cost layer, a starting location(s) layer (with each starting
point encoded with a unique value), and a destination layer.
[Surface](distancecostsurface-details.htm "Applying Distance/Cost - Surface"){#h367733
.jumptemplate target="_self"} and
[Network](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732
.jumptemplate target="_self"} layers can also be included in the
analysis.

Begin with a grid layer with cells encoded with a value representing the
cost of traversing the cell. Cost may be units of fuel, time intervals,
surface roughness, surface gradient, or a combination of these and other
factors. Execute the **Distance/Cost** command with the destination
layer specified as the **Source layer**, the cost layer specified as the
**With cost** layer, a **Maximum distance** value sufficient to traverse
beyond the boundaries of the cost layer from the starting location, and
the **Path back** option specified for the **Result layer**.

Run the **Distance/Cost** command a second time, using the **Path back**
**Result layer** as the **Out of network layer** and the starting
location(s) as the **Source layer**. Use the **Source value** option for
the **Result layer** to produce a grid layer in which the path from the
starting location(s) to the destination location is encoded with the
value of the starting point(s).

[]{#o371461}

###### Finding the Cheapest Route {#t371461 .heading6}

To determine cheapest route, at least three grid layers are required: a
cost layer, a starting location layer, and a destination location layer.
[Surface](distancecostsurface-details.htm "Applying Distance/Cost - Surface"){#h367733_2
.jumptemplate target="_self"} and
[Network](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732_2
.jumptemplate target="_self"} layers can also be included in the
analysis.

A constant value can be specified in the value field if the cost of
moving from one cell to the next remains the same over the entire grid
layer (e.g., a rental car company\'s cost per mile of travel). If the
cost is variable, then construct a grid layer that specifies the cost of
moving from one cell to the next. Cost can be surface roughness, traffic
volume, steepness, fuel cost, time, or other impediments to travel.

Begin with a layer representing the starting location(s) for
distance/cost measurement. This can be a
[rasterized](glossary.htm#o368998 "Raster"){#h369017 .jumptemplate
target="_self"} feature class or any grid layer. The starting point(s)
should be a non-VOID value; the other cells should have the value VOID.

Next, create a travel cost grid layer depicting the costs for various
routes. For example, the cost of moving from cell to cell could be units
of fuel. It might cost 0.025 units of fuel to traverse highway cells and
0.033 units of fuel to traverse urban road cells.

To restrict the movement of the cost measurement, assign an extreme
value that exceeds the **Maximum distance** value. This will prevent the
movement from entering certain cells (e.g., if the cost grid layer were
a road network, assigning an extreme cost value to the non-road areas
ensures that the measurement never leaves the road). An [Into Network
layer](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732_3
.jumptemplate target="_self"} and/or an [Out of network
layer](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732_4
.jumptemplate target="_self"} will also restrict movement to the
directions allowed by the network layers.

Assume that the fuel tank can hold a maximum of 650 units (e.g., liters
or gallons) of fuel. This value will be the **Maximum distance**. Use
the **Distance/Cost** command to measure this \"distance\" in units of
fuel (i.e., specify **None** for the **Maximum distance** units). The
650 units will be used up in 26,000 highway cells or 19,697 urban road
cells. If the movement were to pass through a cell diagonally, then the
cost would be approx. 1.41421\... times the cost cell value.

The **Distance/Cost** command will measure cost until 650 units have
been accumulated or the bounds of the layer exceeded. The value assigned
to each cell represents the lowest cumulative travel cost for each cell.

To determine the cheapest route through a road network in terms of fuel,
perform the **Distance/Cost** command twice, once from the starting
location and once from the destination location, both with the
**Distance/Cost** option specified for the **Result Layer**. Add the two
resulting layers together. The optimal route will have the lowest cost.

[]{#o371462}

###### Determining Travel Time {#t371462 .heading6}

To determine travel time, at least two grid layers are required: a grid
layer with cell values representing the time required to traverse a
cell, and a starting location layer.
[Surface](distancecostsurface-details.htm "Applying Distance/Cost - Surface"){#h367733_3
.jumptemplate target="_self"} and
[Network](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732_5
.jumptemplate target="_self"} layers can also be included in the
analysis.

Driving speeds can easily be translated into cell traversal times. In
the case of a grid layer with a cell resolution of 30 m, a highway grid
cell can be traversed horizontally or vertically in 1.07 seconds at 100
km/h (\~60 mph) and in 2.14 seconds at 50 km/h (\~30 mph). Use the
**[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command to change the values of a road network layer
from highway speeds to cell traversal times. This layer will become the
**With cost** layer for the **Distance/Cost** command.

Run **Distance/Cost** with the starting location grid layer as the
**Source layer** and the cell traversal time layer as the **With cost**
layer. Specify a **Maximum distance** with units of **None**. Specify a
**Distance/Cost** **Result layer.** The resulting grid layer will be
encoded with accumulated travel times from the starting location(s).

[Distance/Cost -
Examples](distancecost-example.htm "Distance/Cost Example"){#h367737
.jumptemplate target="_self"}
