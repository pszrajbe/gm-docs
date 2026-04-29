##### Area Example {#t367375 .heading5}

### Using Area to Calculate the Total Area of Zones or Polygons {#using-area-to-calculate-the-total-area-of-zones-or-polygons .heading3}

The **Area** command can be used to calculate the area of different
[zones](glossary.htm#o368999 "Zone"){#h369018 .jumptemplate
target="_self"} or different non-contiguous areas of the same zone in
the **Source layer**.

In this example, the **Area** command is used to calculate the area of
all polygons within the same zone of a **Source layer** -- in this case,
forested areas. Each unique forest patch within the **Source layer** has
a unique value. If this is not the case in the available data, use a
combination of **[Recode](recode-details.htm "Recode"){#h367473
.jumptemplate target="_self"}** and
**[Clump](clump-details.htm "Clump"){#h367474 .jumptemplate
target="_self"}** to create the **Source layer**.

![](o368218.png){#f368218 .hgdalloutputslinkedgeomediatemplate
height="364" width="457" vspace="0" hspace="0" align="bottom"
border="0"}

The **Area** command is used to calculate the size of each forest patch.
The **Ignore cell value** VOID is chosen and all VOID cells are assigned
VOID in the **Result layer**. The cells in the **Result layer** have
been assigned values based on the total size of the zone to which they
belong. The legend entries have been grouped to facilitate viewing the
layer values.

![](o368219.png){#f368219 .hgdalloutputslinkedgeomediatemplate
height="355" width="322" vspace="0" hspace="0" align="bottom"
border="0"}

### Using Area to Calculate the Area of Polygons Over a Surface. {#using-area-to-calculate-the-area-of-polygons-over-a-surface. .heading3}

By specifying a surface layer within the **Beveled** frame, change in
the elevation of each cell is considered in the area calculation. In
this example, the area of each soil polygon is calculated with the
underlying topography taken into account.

![](o368220.png){#f368220 .hgdalloutputslinkedgeomediatemplate
height="268" width="421" vspace="0" hspace="0" align="bottom"
border="0"}

Each soil type in this layer has been assigned a unique value. There are
123 unique values representing soil polygons in this layer. A United
States Geological Survey (USGS) DEM is specified as the surface layer.

![](o368221.png){#f368221 .hgdalloutputslinkedgeomediatemplate
height="280" width="217" vspace="0" hspace="0" align="bottom"
border="0"}

If the **Cell area** is selected as the return type, the **Result
layer** will contain a matrix of cells in which each cell has been
encoded with a value representing its area, based on the partitioning
scheme discussed above.

![](o368222.png){#f368222 .hgdalloutputslinkedgeomediatemplate
height="365" width="460" vspace="0" hspace="0" align="bottom"
border="0"}

The five-cell by five-cell matrix of the [Query Raster
Values](ControlsAndTools-Details.htm "Edit Window - Viewing Controls and Tools"){#h371602
.jumptemplate target="_self"} tool shows that the center cell has been
encoded with the value 795.196. This value is less than the 900 square
meters typically expected (30 m \* 30 m = 900 sq. m) because this
particular cell is located at the boundary of two soil classes, and both
inferred shape and elevation are used to determine cell area. When the
inferred shape of the cell boundary results in a partitioning or
beveling of one or more cell corners, some or all of the partitioned
corner area is transferred to neighboring cells. Partitioning may
increase or decrease the area of a cell, depending on whether a bevel is
added or taken away from the cell. The darker cells in the matrix are
all less than 900 square meters; these are all beveled boundary cells.

If the **Zone area** is selected as the return type, the **Result
layer** will contain a matrix of cells where each cell is encoded with a
value representing the area of its zone.

![](o368223.png){#f368223 .hgdalloutputslinkedgeomediatemplate
height="362" width="450" vspace="0" hspace="0" align="bottom"
border="0"}

The matrix in this **Result layer** depicts the area for two of the 123
soil classes. The area values are 176664 and 136071 respectively. The
areas for each of the zones were calculated using the partitioning
scheme described above.

[Area](area-details.htm "Area"){#h367805 .jumptemplate target="_self"}

[Area Troubleshooting](area-errors.htm "Area Troubleshooting"){#h368217
.jumptemplate target="_self"}

####  {#section .heading4}
