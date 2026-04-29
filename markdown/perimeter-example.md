##### Perimeter Example {#t367392 .heading5}

The **Perimeter** command is useful for determining the perimeter length
of groups of cells with the same value that represent area features in
the **Source layer**. This command can be used to determine the
perimeter length of areas occupied by crops, rock types, soil types,
tree cover, catchments, electoral zones, postal code zones, and many
other area-based features of the landscape.

### Measuring Land Parcel Perimeters {#measuring-land-parcel-perimeters .heading3}

In this example, the perimeter of each parcel of land in the city map
**Source layer** is calculated. The street network has been assigned the
value VOID, and will be ignored when determining the perimeter of each
parcel.

![](o368257.png){#f368257 .hgdalloutputslinkedgeomediatemplate
height="231" width="450" vspace="0" hspace="0" align="bottom"
border="0"}

Each polygon from the **Source layer** is assigned a value in the
**Result layer** based on the length of its perimeter.

![](o368258.png){#f368258 .hgdalloutputslinkedgeomediatemplate
height="239" width="470" vspace="0" hspace="0" align="bottom"
border="0"}

The zones in the **Result layer** have been grouped for convenience.

### Measuring the Perimeter of Polygons Over a Surface {#measuring-the-perimeter-of-polygons-over-a-surface .heading3}

By specifying a surface layer within the **Beveled** frame, the change
in elevation of each cell is considered in the perimeter length
calculation. In this example, the perimeter length of each soil type is
calculated with the underlying topography taken into account.

![](o368259.png){#f368259 .hgdalloutputslinkedgeomediatemplate
height="266" width="422" vspace="0" hspace="0" align="bottom"
border="0"}

Each soil type in this layer has been assigned a unique value. There are
123 unique values representing soil polygons in this layer. A United
States Geological Survey (USGS) Digital Elevation Model (DEM) is
specified as the surface layer.

![](o368260.png){#f368260 .hgdalloutputslinkedgeomediatemplate
height="281" width="216" vspace="0" hspace="0" align="bottom"
border="0"}

If the **Cell perimeter** is selected as the return type, the **Result
layer** will contain a matrix of cells in which each cell is encoded
with a value representing its perimeter length, based on the
partitioning scheme described above.

![](o368261.png){#f368261 .hgdalloutputslinkedgeomediatemplate
height="350" width="467" vspace="0" hspace="0" align="bottom"
border="0"}

This example used a **Source layer** with a cell resolution of 30
meters, so the results are in meters. The five-cell by five-cell matrix
of the [Query Raster
Values](ControlsAndTools-Details.htm "Edit Window - Viewing Controls and Tools"){#h371602
.jumptemplate target="_self"} tool shows that the center cell has been
encoded with the value 46.8551. This value represents the perimeter
length of that cell. Non-boundary cells are encoded with the value 0.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} It may appear that there is more
than one zone with the same value, but the difference occurs in the
fourth decimal; this would show if the legend were reformatted.

If the **Zone perimeter is selected as the return type, the Result
layer** will contain a matrix of cells in which each cell is encoded
with a value representing the perimeter length of its zone.

![](o368262.png){#f368262 .hgdalloutputslinkedgeomediatemplate
height="342" width="470" vspace="0" hspace="0" align="bottom"
border="0"}

The resulting layer contains the original soil class polygons; however,
each cell within the soil class has been encoded with the total
perimeter value for the entire class. The five-cell by five-cell matrix
of the **Query Raster Values** tool shows that the center cell has been
encoded with the value 5176.63. This value represents the total
perimeter in meters for this soil polygon. The matrix depicts the
perimeter for two of the 123 soil classes. The area values are 5176.63
and 204372 respectively. This type of information is useful when
comparing crop yields based upon soils classes.

[Perimeter](perimeter-details.htm "Perimeter"){#h367806 .jumptemplate
target="_self"}

[Perimeter
Troubleshooting](perimeter-errors.htm "PerimeterTroubleshooting"){#h368256
.jumptemplate target="_self"}
