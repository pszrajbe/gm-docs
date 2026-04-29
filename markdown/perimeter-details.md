#### Perimeter {#t367390 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Zone \>
Perimeter.**

The **Perimeter** command calculates the perimeter length of each
[cell](glossary.htm#o368981 "Cell"){#h372103 .jumptemplate
target="_self"} or [zone](glossary.htm#o368999 "Zone"){#h369018
.jumptemplate target="_self"} in the **Source layer**.

**Perimeter**\'s **Beveled** option encodes the cells in the **Result
layer** with perimeter length values based on the inferred shape of the
area feature boundaries in the **Source layer**. (See the **Beveled**
Details section below for an explanation of inferred shape.)

**Perimeter**\'s **Over surface layer** option includes the elevation of
each cell relative to its neighboring cells in the calculation. A
sloping cell surface has a greater length than a planar cell surface.
Combining **Over surface layer** with the beveling scheme greatly
increases the accuracy of the perimeter length calculation.

### Inputs {#inputs .heading3}

The **Source layer** typically has groups of cells that collectively
comprise an area-based phenomenon, such as deposits of glacial till or
the area of fields of various crop types. The cell values of the
features may be of
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data. Calculating perimeter length based
on point data does not make sense since, by definition, point features
do not have area or length.

Use the **Over surface layer** option to specify a layer containing a
model of a continuous surface. Most commonly, this refers to a Digital
Elevation Model ([DEM](glossary.htm#o368989 "DEM"){#h370984
.jumptemplate target="_self"}). The **Over surface layer** option
includes vertical change in the perimeter length calculations,
increasing the accuracy of the calculation.

### Results {#results .heading3}

There are two output options: **Zone perimeter** and **Cell perimeter**.

The **Zone perimeter** option calculates the perimeter length for each
zone in the **Source layer**. This option works with both beveling
options.

The **Cell perimeter** option calculates the perimeter length of each
cell based on the inferred shape of the area feature boundary. This
option is available only with the **Beveled** option.

Cells off the edge of the grid layer are assumed to be VOID when
calculating values for cells on the top and right-side edges of the grid
layer.

### Non-Beveled Details {#non-beveled-details .heading3}

The **Non-Beveled** option calculates the perimeter length for each zone
in the **Source layer**. This option bases the length calculation on the
number of perimeter cells in each zone and the cell resolution.

Use the **Ignore Cell Value** field to specify a value for which the
perimeter calculation will not be performed. Normally \"VOID\" is used
as a background value, but any valid number can be specified. Leave this
field blank if all cells in the **Source layer** are to be considered in
the calculation.

Using the **Store original value as text** option retains the original
value with which the calculated perimeter is associated. If more than
one zone has the same perimeter length, both will be assigned the same
value and their associated original zone values will be stored as
comma-delimited text in the text field of the legend.

### Beveled Details {#beveled-details .heading3}

The **Beveled** option calculates the perimeter length for every zone in
the **Source layer**. It uses a boundary partitioning scheme based on
concepts developed by Dana Tomlin for his Map Algebra. This method of
perimeter length calculation is more accurate than the **Non-Beveled**
option because it takes into account the sub-cell shape of the boundary
between adjacent area features.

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
perimeter length of a partitioned cell is transferred to a neighboring
cell.

For example, in the following figure, the perimeter length assigned to
each of these four cells has been color-coded. The bottom left cell is
not partitioned. All the blue perimeter lengths, including the blue
triangle from the top right cell, are assigned to the top left cell. All
the red perimeter lengths, including the red triangle from the top right
cell, are assigned to the bottom right cell. The perimeter of the white
cell in the top right corner is reduced by the amount of the blue and
red triangles, because these areas have been partitioned to other cells.

![](o368253.png){#f368253 .hgdalloutputslinkedgeomediatemplate
height="106" width="106" vspace="0" hspace="0" align="bottom"
border="0"}

[Perimeter Example](perimeter-example.htm "Perimeter Example"){#h368255
.jumptemplate target="_self"}

[Perimeter
Troubleshooting](perimeter-errors.htm "PerimeterTroubleshooting"){#h368256
.jumptemplate target="_self"}
