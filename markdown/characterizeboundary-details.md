#### Characterize Boundary {#t367380 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Zone \>
Characterize Boundary.**

The **Characterize Boundary** command assigns descriptive values to the
boundary cells of area features. (See the Details section below for an
expanded explanation.)

Use the **Characterize Boundary** command to encode cells in a grid
layer of area-based features, such as land use, land cover, census
tracts, soil or vegetation type, surface or bedrock geology, states,
countries, or neighborhoods.

### Inputs {#inputs .heading3}

The **Characterize Boundary** Command takes a **Source layer** of
area-based features. Its data values can be either [fixed
point](glossary.htm#o368992 "Fixed-Point Number"){#h369053 .jumptemplate
target="_self"} or [floating
point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"}, and it can contain VOID cells.

### Results {#results .heading3}

The **Result layer** will be of fixed type and will contain a maximum of
16 zones. Characterize Boundary assigns one of fifteen values, numbered
0 through 14, to cells on the boundaries of area features; a VOID value
is returned in instances where boundary conditions do not exist.

### Details {#details .heading3}

The following figure shows the 15 possible shapes, and the assigned
values, that area boundaries can have. It is adapted from concepts
developed by Dana Tomlin for his book *Geographic Information Systems
and Cartographic Modeling,* published by Prentice-Hall, Englewood
Cliffs, NJ, 1990.

![](o368214.png){#f368214 .hgdalloutputslinkedgeomediatemplate
height="469" width="378" vspace="0" hspace="0" align="bottom"
border="0"}

In each case, the boundary condition at the top right corner of the
lower left cell is being characterized, and is represented by the
partitioning value. The dashed and solid lines represent the original
and adjusted locations of the cell boundaries respectively. The shading
represents the arrangement of different input values relative to the
cell being assigned. Cells are beveled depending on the similarities and
dissimilarities of the input values.

Imagine looking inside a grid layer cell that represents the boundary of
an area feature. The boundary either passes through the cell or follows
the edge of the cell, depending on the arrangement of values in the
upper, upper-right, and right adjacent cells to the cell being
characterized.

When values are calculated for cells on the top and right edges of the
grid layer, the cells beyond the edge of the grid layer are assumed to
be VOID.

[Characterize Boundary
Example](characterizeboundary-example.htm "Characterize Boundary Example"){#h368226
.jumptemplate target="_self"}
