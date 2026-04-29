#### Length {#t367208 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Path \>
Length.**

The **Length** command calculates the length of linear features in a
**Source layer.**

### Inputs {#inputs .heading3}

The **Length** command requires a **Source layer** of linear features. A
linear feature in a grid layer is defined as a chain of two or more
connected cells, with each cell in the chain having the same value; the
linear features can have any value but VOID. Features not meeting this
definition are treated as point features and are encoded with a length
value of 0.0.  The Source layer must be of type
[fixed](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} when using the "Total length" option;
however, the Source layer can be of type fixed or
[float](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} when using the "Cell length" option.

The **Length** command can take an optional **Surface layer**, which
supplies terrain elevation data. When a **Surface layer** is specified,
elevation is included in the length calculation. The layer must be a
continuous surface grid layer of either fixed-point or floating-point
values.

### Results {#results .heading3}

The **Length** command always creates a **Result layer** of floating
point data. The cell data values give either the length of the
individual cell, or the total length of the linear feature, depending on
the option (**Cell length** or **Total length**) specified by the user.

### Details {#details .heading3}

When the **Total length** option is selected, the values of the **Result
layer** give the total lengths of linear features. When the **Cell
length** option is selected, the values of the **Result laye**r give the
lengths of the individual cells.

The shapes used to determine a cell\'s length are based on concepts
developed by Dana Tomlin in the book *Geographic Information Systems and
Cartographic Modeling*, published by Prentice-Hall, Englewood Cliffs,
NJ, 1990.

Tomlin shows 47 possible linkages that a cell representing a linear
feature may have:

![](o367750.png){#f367750 .hgdalloutputslinkedgeomediatemplate
height="424" width="350" vspace="0" hspace="0" align="bottom"
border="0"}

Length is determined by summing the lengths of line segments at the
sub-cell level. The grid model of spatial data representation permits
eight possible directions for contact between cells. If a cell is
considered part of a linear feature, then the linear feature (which, by
definition, has a length but no width) passes through the cell in one of
the eight directions, through the center, and out in one or more of the
seven remaining directions. The linear feature may also terminate at the
cell center.

The above figure gives the approximate value that the **Length** command
uses as a multiplier. This multiplier is applied to the cell resolution
length to determine the length of the cell. For example, a cell with the
following linkage configuration and a cell resolution of 100 meters will
produce the following length:

![](o367751.png){#f367751 .hgdalloutputslinkedgeomediatemplate
height="101" width="140" vspace="0" hspace="0" align="bottom"
border="0"}

The total length of the cell is 1.2. This is the sum of two segments:
the horizontal segment with a length of 0.5 and the diagonal segment
with a length of approximately 0.7. This value is used as a multiplier
with the cell resolution of 100 meters to yield a cell length of
approximately 120 meters.

The **Length** command analyzes the **Source layer** and assigns values
to every cell that represents a linear feature, based on the cell\'s
relationship to its nearest neighbors. Horizontal and vertical linkages
are established first and take precedence over diagonal linkages. If a
cell is linked to another through a vertical or horizontal linkage, it
cannot also be linked diagonally.

![](o367752.png){#f367752 .hgdalloutputslinkedgeomediatemplate
height="135" width="303" vspace="0" hspace="0" align="bottom"
border="0"}

[Length Example](length-example.htm "Length Example"){#h367753
.jumptemplate target="_self"}

[Length
Troubleshooting](length-errors.htm "Length Troubleshooting"){#h367754
.jumptemplate target="_self"}
