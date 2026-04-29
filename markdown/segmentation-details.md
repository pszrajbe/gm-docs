#### Segmentation {#t367212 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Path \>
Segmentation.**

The **Segmentation** command was designed for use in hydrologic
analysis. It identifies segments in a stream or other network, and
produces an output layer in which each segment has a unique value.

Stream segments are the sections of a stream that connect two successive
junctions, a junction and an outlet, or a junction and a headwater. A
junction cell is one into which two or more cells flow. An outlet cell
is one that has no outflow, or which flows into a VOID cell or off the
grid layer. A headwater cell is a cell into which no neighbors flow, but
which has flow out into a neighbor.

### Inputs {#inputs .heading3}

The command requires two input grid layers: a stream network layer (the
**Source layer**), and a **Flow direction layer**. The **Source layer**
defines the location of the stream network. The values of the **Flow
direction layer** provide, for each cell, the direction of flow through
the network, at that point.

When the **Segmentation** command is used as part of a suite of
hydorological analysis commands, the stream network layer is produced by
using the **[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command on the results of the **[Downhill
Accumulation](downhillaccumulation-details.htm "Downhill Accumulation"){#h367758
.jumptemplate target="_self"}** command. The **Flow direction layer** is
produced by the **[Downhill
Path](downhillpath-details.htm "Downhill Path"){#h367583 .jumptemplate
target="_self"}** command.

### Results {#results .heading3}

The **Result layer** of **Segmentation** is a stream link grid layer, in
which each stream segment has a unique value.

### Details {#details .heading3}

The **Segmentation** command is most commonly used in the course of
watershed analysis to segment stream networks in preparation for the
**[Sub-Basin
Delineation](subbasindelineation-details.htm "Sub-Basin Delineation"){#h367759
.jumptemplate target="_self"}** command. A complex watershed will have a
great number of segments.

[Segmentation
Example](segmentation-example.htm "Segmentation Example"){#h367760
.jumptemplate target="_self"}
