##### Fill Gaps Example {#t367388 .heading5}

**Fill Gaps** is typically used to remove unwanted information between
area-based features. For example, when boundaries between grid features
are removed, non-specified areas are left between the area features.

### Removing Unwanted Boundary Cells from a Scanned Map {#removing-unwanted-boundary-cells-from-a-scanned-map .heading3}

A scanned paper map of parcel boundaries is used to create a grid layer
of polygons, each with a unique value. Each parcel can then be used in
further analysis. This example assumes that the area of each parcel
extends to the center of the boundary line.

A scanned map of parcel boundaries typically has two zones: lines and
VOIDs.

![](o368248.png){#f368248 .hgdalloutputslinkedgeomediatemplate
height="298" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

In the example above, the boundary lines have a value of one and the
parcels are VOID. First, use the
**[Recode](recode-details.htm "Recode"){#h367473 .jumptemplate
target="_self"}** command to invert the map, in this case assigning the
boundaries the value of VOID and the parcels a value of 10.

![](o368249.png){#f368249 .hgdalloutputslinkedgeomediatemplate
height="295" width="420" vspace="0" hspace="0" align="bottom"
border="0"}

Use the **[Clump](clump-details.htm "Clump"){#h367474 .jumptemplate
target="_self"}** command to assign unique values to each parcel in the
inverted layer.

![](o368250.png){#f368250 .hgdalloutputslinkedgeomediatemplate
height="288" width="405" vspace="0" hspace="0" align="bottom"
border="0"}

An area of VOID cells between parcels is shown in the five-by-five
window. Using the **Fill Gaps** command with the \"Parcels\" layer as
the **Source layer**, assign values of adjacent parcels to the VOID
areas left by the removed boundary. The \"Parcels\" layer has 17 zones:
16 parcels and the VOID boundary.

![](o368251.png){#f368251 .hgdalloutputslinkedgeomediatemplate
height="255" width="428" vspace="0" hspace="0" align="bottom"
border="0"}

The **Result layer** contains similar parcels to the **Source layer**,
but the VOID cells between the parcels have been encoded with the values
of the adjacent parcels. The five-by-five window covers the same area as
the image above, but shows the new values encoded in the VOID cells. The
**Result layer** has 16 zones representing the 16 parcels.

[Fill Gaps](fillgaps-details.htm "Fill Gaps"){#h368252 .jumptemplate
target="_self"}

####  {#section .heading4}
