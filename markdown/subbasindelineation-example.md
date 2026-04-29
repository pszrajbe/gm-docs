##### Sub-Basin Delineation Example {#t367314 .heading5}

The **Sub-Basin Delineation** command requires two input layers: a
stream segment **Source layer** and a downhill **Flow direction layer**.

To derive a stream segment grid layer, begin with a Digital Elevation
Model ([DEM](glossary.htm#o368989 "DEM"){#h370984 .jumptemplate
target="_self"}). Use the **[Downhill
Path](downhillpath-details.htm "Downhill Path"){#h367583 .jumptemplate
target="_self"}** command with the **Hydrological flow** option to
generate a downhill flow direction layer based on the DEM.

Next, use the **[Downhill
Accumulation](downhillaccumulation-details.htm "Downhill Accumulation"){#h367758
.jumptemplate target="_self"}** command to generate a flow accumulation
grid layer. At this point, examine the flow accumulation layer for
parallel streams and high flow in areas where it is known that no flow
exists. It may be necessary to
[hand-edit](editwindow-details.htm "Edit"){#h367599 .jumptemplate
target="_self"} the DEM and run the **Downhill Path** and **Downhill
Accumulation** commands again.

Use the **[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command to define the extents of the river network by
a minimum flow accumulation cut-off value.

Finally, use the
**[Segmentation](segmentation-details.htm "Segmentation"){#h367763
.jumptemplate target="_self"}** command to assign unique identifiers to
each stream segment.

![](o368004.png){#f368004 .hgdalloutputslinkedgeomediatemplate
height="402" width="430" vspace="0" hspace="0" align="bottom"
border="0"}

Specify the stream segment layer as the **Source layer** and the
downhill flow direction layer as the **Flow direction layer**. The
**Sub-Basin Delineation** command will \"walk\" the flow direction layer
from each non-VOID cell in the stream segment grid layer to find the
watershed boundaries. Each watershed cell is encoded with the value of
its associated stream segment.

![](o368005.png){#f368005 .hgdalloutputslinkedgeomediatemplate
height="402" width="430" vspace="0" hspace="0" align="bottom"
border="0"}

[Sub-Basin
Delineation](subbasindelineation-details.htm "Sub-Basin Delineation"){#h367759
.jumptemplate target="_self"}
