##### Applying Distance/Cost - Distance {#t367203 .heading5}

The main function of the **Distance/Cost** command is to measure
distance. Distance can be measured as a
[Euclidean](glossary.htm#o368991 "Euclidean Distance"){#h371468
.jumptemplate target="_self"} (straight-line) distance, as a
non-Euclidean (incremental or cell by cell) distance over a surface, or
a non-Euclidean distance through a network. Distance is determined by
calculating the shortest path, through all intervening cell centers, to
each VOID cell in the **Source layer** from the non-VOID cells in the
**Source layer**.

By default, the distance to the closest non-VOID cell is encoded in each
VOID cell up to the **Maximum distance** specified. Alternately, the
user can choose to encode the VOID cells with the value of the nearest
source cell, the **Path** from the nearest source cell, or the **Path
back** to the nearest source cell.

Distance measurement is a fundamental function of spatial analysis,
terrain analysis, and propagation modeling. For example, the
**Distance/Cost** command can be used to determine the distance from a
pollution point source to a municipal water intake, to determine which
private properties are affected by a 1 kilometer buffer around a
sensitive wetland, or to determine the distance to the nearest cell
tower from a given location.

[Distance/Cost
Examples](distancecost-example.htm "Distance/Cost Example"){#h367737
.jumptemplate target="_self"}
