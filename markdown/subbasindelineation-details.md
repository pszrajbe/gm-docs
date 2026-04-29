#### Sub-Basin Delineation {#t367313 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Sub-Basin Delineation.**

The **Sub-Basin Delineation** command takes as input a river network
grid layer and produces a layer that depicts the watershed for each
stream segment of the network.

### Inputs {#inputs .heading3}

**Sub-Basin Delineation** requires two input layers: a **Source layer**
and a **Flow direction layer**.

The **Source layer**, typically the result of the
**[Segmentation](segmentation-details.htm "Segmentation"){#h367763
.jumptemplate target="_self"}** command, represents a stream network
divided into discrete stream segments. Stream segments are the sections
of a stream that connect two successive junctions, a junction and an
outlet, or a junction and a headwater. A junction cell is one into which
two or more cells flow. An outlet cell is one that has no outflow, or
which flows into a VOID cell or off the grid layer. A headwater cell is
a cell in the flow direction grid layer into which no neighbors flow,
but which has flow out into a neighbor. All cells making up a given
stream segment have the same value; each stream segment has a unique
value.

Instead of stream segments, a set of uniquely identified points can be
provided as the **Source layer**. The points could represent the
locations of basin outlets, bridges, culverts, dams, stream gauges, etc.

The **Flow direction layer**, usually the result of applying the
**[Downhill Path](downhillpath-details.htm "Downhill Path"){#h367583
.jumptemplate target="_self"}** command to a hydrologically corrected
(depressionless) DEM, is a layer of cardinal downhill flow directions.
There are nine possible values in the **Flow direction layer**: 0=No
Flow, 1=E, 2=SE, 4=S, 8=SW, 16=W, 32=NW, 64=N, and 128=NE. A layer
depicting ambiguous flow (i.e., flow in more than one direction) cannot
be used.

### Results {#results .heading3}

The **Sub-Basin Delineation** command produces a grid layer of area
features, with each area feature defining the watershed for one stream
segment. The watershed for a stream segment is made up of all the cells
that are directly uphill from the cells of the stream segment. All cells
making up a given watershed have the same value; each watershed has a
unique value.

[Sub-Basin Delineation
Example](subbasindelineation-example.htm "Sub-Basin Delineation Example"){#h368003
.jumptemplate target="_self"}
