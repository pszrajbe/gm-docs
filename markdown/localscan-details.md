#### Local Scan {#t367216 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Statistical \>
Local Scan.**

**Local Scan** creates an output layer of local summary statistics based
on the input layer cell values found within a scanning window.

### Inputs {#inputs .heading3}

**Local Scan** works best on a **Source layer** of sparse data or
discrete data points, rather than continuous data. Exceptions to this
are the **Statistic** options **Average**, **Median**, **Maximum** and
**Minimum**, which work well with continuous data sets such as Digital
Elevation Models ([DEMs](glossary.htm#o368989 "DEM"){#h370984
.jumptemplate target="_self"}). The **Source layer** data type can be
either [fixed point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} or [floating
point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"}.

A **Mask layer** can be specified to limit input values to defined
areas. When a **Mask layer** is used, statistics are computed only for
those cells of the **Source layer** that correspond spatially to
non-VOID cells in the **Mask layer**.

### Results {#results .heading3}

**Local Scan** produces a **Result layer** in which the value of each
cell is the summary statistic computed for the corresponding cell of the
**Source layer**. The **Result layer** will be of fixed point data type
when the **Diversity** and **Density** statistics are computed. When any
other statistic is specified, the **Result layer** will be the same type
as the **Data layer**.

### Details {#details .heading3}

The scanning window can be either **Round** or **Square**, as specified
by the **Window shape** parameter.

**The Window size** parameter defines the magnitude and units of the
scanning window diameter (for a round window) or side (for a square
window.

When the **Beyond** parameter is greater than 0, the scanning window has
a round \"hole\" in it, with the radius of the hole specified by the
parameter.

When combined, the parameters can specify window shapes that are square,
round, doughnut-shaped, or square with a round hole in the center:

![](o367765.png){#f367765 .hgdalloutputslinkedgeomediatemplate
height="161" width="215" vspace="0" hspace="0" align="bottom"
border="0"}

The values of the cells within the window are used to compute the
summary statistic for the cell at the center of the window. The window
moves from cell to cell, left to right, and top to bottom.

![](o367766.png){#f367766 .hgdalloutputslinkedgeomediatemplate
height="135" width="162" vspace="0" hspace="0" align="bottom"
border="0"}

The statistics that can be computed are (in the order in which they
appear in the drop-down list):

**Total**: the sum of all values in the window. Values at the edge of
the layer are interpolated.

**Sum**: the sum of all values in the window. Values at the edge of the
layer are not interpolated.

**Average**: the statistical mean of the non-VOID values in the window.
Useful for smoothing data.

**Maximum**: the largest value in the window.

**Minimum**: the smallest value in the window.

**Median**: the median of the values in the window.

**Majority**: the most commonly occurring cell value in the window. If
there is a tie, the largest tying value.

**Minority**: the smallest value in the window. If there is a tie, the
largest tying value.

**Deviation**: the absolute value of the difference between the value of
the center cell and the mean of the values in the window.

**Diversity**: the number of different cell values in the window.

**Density**: the number of non-VOID cells in the window. Useful for
identifying areas of extreme (high or low) data density.

**Proportional**: the percentage of cells, including the center cell,
that have the same value as the center cell.

**Variance**: the variance of the values in the window.

**Standard Deviation**: the standard deviation of the values in the
window.

**Percentile**: the value below which a specified percentage of the
values in the window fall. This is given by the **Percentile**
parameter, which can be entered only when the **Percentile** statistic
has been chosen.

[Local Scan
Example](localscan-example.htm "Local Scan Example"){#h367767
.jumptemplate target="_self"}

[Local Scan
Troubleshooting](localscan-errors.htm "Local Scan Troubleshooting"){#h367768
.jumptemplate target="_self"}
