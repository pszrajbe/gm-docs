#### Buffer {#t367377 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Zone \>
Buffer.**

The **Buffer** command defines a distance or cost buffer from a source
location to a specified distance or cost. For more complex buffers that
restrict movement using a network layer (such as a flow direction layer)
use the
**[Distance/Cost](distancecost-details.htm "Distance/Cost"){#h367582
.jumptemplate target="_self"}** command.

The **Buffer** command\'s options can be used independently or in
combination, allowing a wide variety of input and results. **Buffer** is
a very powerful tool for data creation, spatial analysis, terrain
analysis, and surface propagation modeling.

**Buffer** generates both standard [Euclidean
distance](glossary.htm#o368991 "Euclidean Distance"){#h371468
.jumptemplate target="_self"} buffers, as well as non-Euclidean distance
buffers that take into account elevation change, uphill and/or downhill
directions, and friction/cost values that represent surface
characteristics. The non-Euclidean buffers are modified by the shape and
character of the terrain over which they are being measured.

### Inputs {#inputs .heading3}

The **Source layer** defines the locations from which the buffer is to
be measured. Source points, lines, or areas are non-VOID cells, and
cells into which distance is to be measured are VOID cells.

### Results {#results .heading3}

There are four output options:
[Distance](distancecostdistance-details.htm "Applying Distance/Cost - Distance"){#h367735
.jumptemplate
target="_self"}**/**[Cost](distancecostcosts-details.htm "Applying Distance/Cost - Costs"){#h367734
.jumptemplate target="_self"}, [Source
value](distancecostproximity-details.htm "Applying Distance/Cost - Proximity"){#h367736
.jumptemplate target="_self"},
[Path](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732
.jumptemplate target="_self"}, and [Path
back](distancecostnetwork-details.htm "Applying Distance/Cost - Networks"){#h367732_2
.jumptemplate target="_self"}.

When **Distance/cost** is chosen, the **Result layer** values give
distance or cost from the source points, lines, and/or areas. The
distances or costs are measured incrementally. The value for each cell
in the **Result layer** is the distance from one cell to the next plus
the distance already accumulated to the cell.

When **Source value** is chosen, the **Result layer** provides proximity
information. Cells corresponding to VOID cells in the **Source layer**
are encoded with the value of the closest source (non-VOID) cell.

Both the **Path** and **Path back** options produce **Result layers**
that are network layers. Cell values specify allowable direction(s)
either out from, or into, the cell, with 1 = E, 2 = SE, 4 = S, 8 = SW,
16 = W, 32 = NW, 64 = N, 128 = NE. The directional value are additive,
so that 131, which is equal to 1 +2 + 128, indicates that E, SE, and NE
are all allowable directions.

When **Path** is chosen, the **Result layer** cell values specify the
allowable direction(s), outward from the source cell(s), for the
shortest, most efficient path, with the fewest turns. Similarly, the
**Path back** option produces a **Result layer** with cell values
specifying the allowable direction(s) from the cell back to the source
cell(s). When a layer created using either the Path or Path back option
is viewed in the grid Edit Window,

The **Path** and **Path back** options are intended for use with the
**Over surface** option and/or the **With cost** option, and will give
the most meaningful results when used with some combination of these
parameters.

The **Result layer** will be of the same data type and precision as the
**Maximum extent**. For example, if a distance of 30.00 kilometers is
specified, then the **Result layer** data type will be
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"}, with two decimals of precision.

### Details {#details .heading3}

Only the **Source layer** and the **Maximum extent** parameters are
required to run the **Buffer** command. The **Maximum extent** value
specifies the maximum extent (or spread) of the command, and the units
of measure to be used. The default value is 24 cells.

When only the **Source layer** and **Maximum extent** are specified, a
standard Euclidean (straight-line) buffer is computed.

The other inputs, [Over surface
layer](distancecostsurface-details.htm "Applying Distance/Cost - Surface"){#h367733
.jumptemplate target="_self"} and [With
cost](distancecostcosts-details.htm "Applying Distance/Cost - Costs"){#h367734_2
.jumptemplate target="_self"}, are optional. These options modify
movement from the source points, lines, and/or areas, and will return a
non-Euclidean buffer. In these cases, the buffer distance is calculated
incrementally from cell center to cell center, based on either the cell
resolution of the **Source laye**r for distance determination, or the
specified cost for **With cost** determination.

The **Over surface** layer option specifies a layer of elevation values.
(Most commonly, this is a Digital Elevation Model
([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}).) The elevation values are used to include vertical
change in the calculation of distance and cost buffers. This increases
the accuracy of distance and proximity calculations over traditional
distance and proximity buffer creation. When a surface layer has been
specified, the buffer distance calculation can be restricted to
**Uphill** or **Downhill** directions, allowing the modeling of fluid
and gas movements. The default restriction is **None**.

The **With cost** parameters are used to apply a friction or impediment
to movement, by either a **With cost layer** or a globally applied
**Value**. Cell values of the **With cost** layer represent the cost of
passing straight through the cell. The cost of passing diagonally
through the cell is the cell value multiplied by the square root of 2
(approx. 1.41421). When the cost is entered as a **Value**, computations
are made as if a uni-valued **cost layer** was applied.

Cost can be any unit of measure that the user requires: fuel
consumption, surface roughness, time, or other user-assigned weighting.
For example, cost can be measured as a travel time (e.g., the time to
traverse a single cell) or a travel cost (e.g., the quantity of fuel).

[Buffer Example](buffer-example.htm "Buffer Example"){#h368225
.jumptemplate target="_self"}
