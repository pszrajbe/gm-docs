#### Distance/Cost {#t367200 .heading4}

On the **Grid** tab, in the **Path** panel, click **Path \>
Distance/Cost.**

Use the **Distance/Cost** command for applications related to measuring
distance, calculating cost of movement, determining proximity, and
defining paths. The **[Buffer](buffer-details.htm "Buffer"){#h367581
.jumptemplate target="_self"}** command contains a subset of the
**Distance/Cost** command.

**Distance/Cost** measures distance incrementally. The value for each
cell in the **Result layer** represents the distance from one cell to
the next plus the distance already accumulated by the cell.

The **Distance/Cost** command\'s many options can be used independently
or in combination, allowing for a wide variety of inputs and results.
This is a powerful tool for data creation, spatial analysis, terrain
analysis and surface propagation modeling.

### Inputs {#inputs .heading3}

The **Distance/Cost** command requires at least one **Source layer**,
and **Maximum distance** parameters. The **Source layer** contains the
locations of cells from which distance or cost is to be measured. Source
points, lines, or areas are composed of non-VOID cells; cells into which
distance is to be measured are VOID cells.

Use the **Maximum distance** field to specify the maximum distance (or
spread) of the command, and the units of measure to be used.

The other inputs - [Into network
layer](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732
.jumptemplate target="_self"}, [Out of network
layer](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732_2
.jumptemplate target="_self"}, [Over surface
layer](distancecostsurface-details.htm "Applying Distance/Cost - Surface"){#h367733
.jumptemplate target="_self"}, and [With
cost](distancecostcosts-details.htm "Applying Distance/Cost - Costs"){#h367734
.jumptemplate target="_self"} - are optional. These options restrict
movement from the source points, lines, and/or areas.

The **Into network layer** and **Out of network layer** options specify
layers in which the cell values represent permitted directions of travel
either into or out of the cell. Examples of network layers are road
networks, river networks, and continuous surface networks that might
represent ocean currents, wind directions, or downhill paths.

Directions are encoded using values based on powers of two, where 1=E,
2=SE, 4=S, 8=SW, 16=W, 32=NW, 64=N, and 128=NE. This directional scheme
is additive. For example, movement along a cell representing a segment
of an east-west running road is permitted in both these directions (east
and west), but not any others. This road segment cell would be encoded
with the value 1+16=17.

![](o367731.png){#f367731 .hgdalloutputslinkedgeomediatemplate
height="167" width="161" vspace="0" hspace="0" align="bottom"
border="0"}

The **Over surface layer** option specifies a layer containing a model
of a continuous surface. Usually this refers to a Digital Elevation
Model ([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}). The **Over surface** option allows vertical change to
be included in distance and cost movement calculations. This option
increases the accuracy of distance and proximity calculations over
traditional distance and proximity surface analysis. In addition, the
surface distance calculation can be restricted to uphill or downhill
directions, allowing for the modeling of fluid and gas movements.

Using the **With cost** option, a friction or impediment to movement can
be applied globally or cell by cell. Cell values of the cost layer
represent the cost of passing straight through the cell. The cost of
passing diagonally is the cell value multiplied by the square root of 2
(approx. 1.41421\...). Cost can be any unit of measure that the user
requires. For example, cost can be measured as a travel time (e.g., the
time to traverse a single cell) or a travel cost (e.g., the quantity of
fuel). Costs can be fuel consumed, surface roughness, time, or other
user-assigned weighting.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} the units of **Cost** are the same
as those specified by the **Maximum distance** parameter. In most cases,
units of **None** (non-linear distance unit) will be specified for
**Maximum distance**.

Distance or cost will be measured as a non-Euclidean distance from cell
to cell. In this case, distance is calculated incrementally from cell
center to cell center, based upon either the cell resolution for
distance determination, or the specified cost for cost determination.

### Results {#results .heading3}

Four output options are available:
[Distance](distancecostdistance-details.htm "Applying Distance/Cost - Distance"){#h367735
.jumptemplate
target="_self"}**/**[Cost](distancecostcosts-details.htm "Applying Distance/Cost - Costs"){#h367734_2
.jumptemplate target="_self"}, [Source
value](distancecostproximity-details.htm "Applying Distance/Cost - Proximity"){#h367736
.jumptemplate target="_self"},
[Path](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732_3
.jumptemplate target="_self"}, and [Path
back](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732_4
.jumptemplate target="_self"}. These can be returned from any
combination of the input parameters and options.

**Distance/Cost** returns a layer of distance or cost values from the
source points, lines, and/or areas. VOID cells in the **Source layer**
will be encoded with the accumulated distance or cost from the nearest
non-VOID cell.

The **Source value** option returns a layer of proximity. VOID cells in
the **Source layer** will be encoded with the value of the closest
non-VOID cell.

**Path** returns a network layer showing the path from the closest
**Source layer** non-VOID cell.

**Path back** returns a network layer showing the path back to the
closest **Source layer** non-VOID cell.

The **Result layer** will be of the same type and precision as the
specified **Maximum distance**. For example, if a distance of 30.00
kilometers is specified, the **Result layer** will be of
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data with two decimals of precision.

[Distance/Cost
Examples](distancecost-example.htm "Distance/Cost Example"){#h367737
.jumptemplate target="_self"}
