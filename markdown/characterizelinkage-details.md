#### Characterize Linkage {#t367197 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Path \>
Characterize Linkage.**

The **Characterize Linkage** command characterizes the cells in a
network **Source layer**, producing a **Result layer** of descriptive
values that indicate the inferred shape of the linear conditions within
the network.

### Inputs {#inputs .heading3}

The **Characterize Linkage** command takes as input a **Source layer**
of linear or network features. The linear features can have any value
but VOID. If two adjacent cells have different data values, they are not
considered to be part of the same linear feature. To distinguish linear
features, assign them different data values. To group linear features,
assign them the same value. The data type of the **Source layer** can be
either [fixed](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or [floating
point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"}.

### Results {#results .heading3}

The **Characterize Linkage** command creates a **Result layer** of data
type fixed. The data values, ranging from 0 to 46, indicate each cell\'s
relationship to its eight adjacent neighbors, according to the linkage
scheme described below.

### Details {#details .heading3}

A linear feature in a grid layer is defined as a chain of two or more
connected cells where each cell in the chain has the same value.
Although cells have two dimensions --- length and width --- linear
features have only one, length. Imagine looking inside a grid layer cell
that represents a segment of a linear feature. The linear feature either
passes through the cell, begins inside the cell and moves out, or enters
the cell and stops. If the linear feature is part of a network, it may
enter and exit the cell in more than one direction.

Horizontal and vertical linkages are established first and take
precedence over diagonal linkages. If a cell is linked to another
through a vertical or horizontal linkage, it cannot also be linked
diagonally.

![](o367725.png){#f367725 .hgdalloutputslinkedgeomediatemplate
height="135" width="303" vspace="0" hspace="0" align="bottom"
border="0"}

The following figure, adapted from Dana Tomlin\'s book *Geographic
Information Systems and Cartographic Modeling*, published by
Prentice-Hall, Englewood Cliffs, NJ, 1990, shows the 47 possible
linkages that a cell representing a linear feature may have:

![](o367726.png){#f367726 .hgdalloutputslinkedgeomediatemplate
height="422" width="348" vspace="0" hspace="0" align="bottom"
border="0"}

The **Characterize Linkage** command assigns values 0 through 46 to
non-VOID input grid layer cells, depending on the relationship of each
cell to its up to eight adjacent neighbors.

[Characterize Linkage
Example](characterizelinkage-example.htm "Characterize Linkage Example"){#h367727
.jumptemplate target="_self"}
