#### Smooth {#t367309 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Surface \>
Smooth.**

The **Smooth** command \"homogenizes\" data by examining a neighborhood
of cells to determine a local average. This command reduces anomalous,
small-scale changes in a continuous surface grid layer, while preserving
general trends.

### Inputs {#inputs .heading3}

**Smooth** takes as **Source layer** a continuous surface layer.

### Results {#results .heading3}

**Smooth** produces a **Result layer** of continuous data from which
small anomalies have been removed.

### Details {#details .heading3}

There are two different smoothing methods available: **Unweighted
average** and **Weighted average**. Both options compute a value for a
target cell based on the cell values in a user-defined neighborhood
around that cell.

When **Unweighted average** is chosen, the neighborhood is defined by
the **Window shape** and **Window size** options. The window can be
either square or round. During processing, the window moves from cell to
cell, left to right, and top to bottom, across the **Source layer**.

The **Unweghted average** can be determined as either the arithmetic
**Average** or the **Median of the neighborhood values**. When the
**Average** option is chosen, the output value for the target cell is
computed as the arithmetic average of the cell values within the window.
When the **Median** option is chosen, the output value for the target
cell is median of the cell values within the window.

When the **Weighted average** option is chosen, a **Filter kernel** is
used to define both the neighborhood and the weighting values used to
compute the output values. The output value, x, is computed as:

![](o367987.png){#f367987 .hgdalloutputslinkedgeomediatemplate
height="61" width="111" vspace="0" hspace="0" align="bottom" border="0"}

where *x*~i~ is the value of the *i*th cell in the window, *w*~i~ is the
corresponding weighting value, and *n* is the number of cells in the
window.

The kernel size can be expanded or contracted by using the **+** and
**-** buttons beneath the **Filter kernel** edit space. Weighting values
are entered by double clicking the relevant cell, and entering the value
from the keyboard. A kernel can be saved to disk using **Save** in the
**Filter kernel** edit space; saved kernels can be loaded by using
**Open** and navigating to the desired file.

The default kernel is a 3-by-3 matrix, with each weight equal to 1, as
shown below:

![](o367988.png){#f367988 .hgdalloutputslinkedgeomediatemplate
height="79" width="79" vspace="0" hspace="0" align="bottom" border="0"}

[Smooth Example](smooth-example.htm "Smooth Example"){#h367989
.jumptemplate target="_self"}

[Smooth
Troubleshooting](smooth-errors.htm "Smooth Troubleshooting"){#h367990
.jumptemplate target="_self"}
