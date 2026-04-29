#### Area {#t367373 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Zone \> Area.**

The **Area** command calculates the area of each
[zone](glossary.htm#o368999 "Zone"){#h369018 .jumptemplate
target="_self"} of the **Source layer**.

The **Area** command is useful for determining the area of
widely-dispersed cells or groups of cells with the same value. This
command can be used to determine the area occupied by crops, rock types,
soil types, tree cover, catchments, electoral zones, postal code zones,
and many other area-based landscape features.

### Inputs {#inputs .heading3}

The **Source layer** typically depicts area-based phenomenon, such as
deposits of glacial till or fields of different types of crops. The
**Source layer** may be of either
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data type.

### Results {#results .heading3}

The **Result layer** contains area information based on the zones of the
**Source layer**. There two output options: **Zone area** and **Cell
area.**

When the **Zone area** option is chosen, the data value of each **Result
layer** zone is the area of the corresponding zone of the **Source
layer**. This option is available for both area computation methods (see
Details below for a description of the methods).

When the **Cell area** option is chosen, the data value of each cell of
the **Result layer** is the area of the corresponding cell of the
**Source layer**. This calculation is based on the inferred shape of the
area-feature boundary (as described in Details below). This option is
available only when the **Beveled** option is selected.

### Details {#details .heading3}

The **Area** command offers two methods of computing areas:
**Non-Beveled** and **Beveled**. Each computational method has several
options.

### Non-Beveled Details {#non-beveled-details .heading3}

When the **Non-Beveled** method is chosen, zone areas are computed based
on cell resolution. The **Area units** field is used to specify the
areal units of the **Result layer** data values. The default **Area
units** are Cells.

Using the **Non-Beveled** method, if the cell resolution of the **Source
layer** is 30 m, and the **Area units** choice is **square meters**, the
area represented by each cell is assumed to be 900 m^2^, and the area of
a zone made up of 143 cells would be computed as 143 x 900 = 128700
m^2^.

The **Ignore Cell Value** field specifies a value for which the area
calculation will not be performed. Normally \"VOID\" is used as a
background value, but any valid number can be specified. Leave this
field blank if all cells in the **Source layer** are to be considered in
the calculation.

When the **Store original value as text** option is chosen, the value of
each **Source layer** zone appears as text in the legend entry for the
corresponding **Result layer** zone.

### Beveled Details {#beveled-details .heading3}

When the **Beveled** method is chosen, cell areas are computed based on
the inferred sub-cell shape of the area feature boundary. This option
uses concepts developed by Dana Tomlin. The **Beveled** method of area
calculation is more accurate than the **Non-Beveled** option because it
takes into account the sub-cell shape of the boundary between adjacent
area features.

An optional **Over surface layer** of continuous elevation data can be
specified. (Most commonly, th**e Over surface layer** is a Digital
Elevation Model ([DEM](glossary.htm#o368989 "DEM"){#h370984
.jumptemplate target="_self"}).) When this option is chosen, the
elevation of each cell relative to its neighboring cells is included in
the area calculation. Including vertical change, combined with the
beveling scheme, greatly increases the accuracy of the area calculation
for each cell.

The following figure details how the sub-cell area segments are
partitioned to each cell under Tomlin\'s boundary partitioning scheme
(*Geographic Information Systems and Cartographic Modeling*, published
by Prentice-Hall, Englewood Cliffs, NJ, 1990):

![](o368214.png){#f368214 .hgdalloutputslinkedgeomediatemplate
height="469" width="378" vspace="0" hspace="0" align="bottom"
border="0"}

The dashed and solid lines indicate the inferred position of the
boundary after partitioning. The target cell is always in the bottom
left of the figure. The boundary being characterized occurs in the top
right corner of that cell. The dashed lines indicate that part of the
area of a partitioned cell is transferred to a neighboring cell.

For example, in the following figure, the area assigned to each of these
four cells has been color-coded. The bottom left cell is not
partitioned. All the blue areas, including the blue triangle from the
top right cell, are assigned to the top left cell. All the red areas,
including the red triangle from the top right cell are assigned to the
bottom right cell. The area of the white cell in the top right corner is
reduced by the amount of the blue and red triangles, because these areas
have been partitioned to other cells.

![](o368215.png){#f368215 .hgdalloutputslinkedgeomediatemplate
height="106" width="106" vspace="0" hspace="0" align="bottom"
border="0"}

[Area Example](area-example.htm "Area Example"){#h368216 .jumptemplate
target="_self"}

[Area Troubleshooting](area-errors.htm "Area Troubleshooting"){#h368217
.jumptemplate target="_self"}
