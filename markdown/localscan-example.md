##### Local Scan Example {#t367218 .heading5}

The concept of the neighborhood is fundamental to grid-based GIS. Over a
mappable surface, the value of a measured phenomenon is often dependent
on the proximity of nearby values.

Use **Local Scan** to characterize boundaries between different zones,
calculate local statistics, smooth data, remove anomalous values, define
transitions from one zone to another, or determine local uniformity or
density.

**Local Scan** computes twelve possible statistics. Each of the examples
below is based on the following five-cell by five-cell **Source layer**:

![](o367769.png){#f367769 .hgdalloutputslinkedgeomediatemplate
height="137" width="136" vspace="0" hspace="0" align="bottom"
border="0"}

and a three-cell by three-cell round scanning window:

![](o367770.png){#f367770 .hgdalloutputslinkedgeomediatemplate
height="106" width="164" vspace="0" hspace="0" align="bottom"
border="0"}

### Sum/Total {#sumtotal .heading3}

The **Result layer** data values are the sum of the **Source layer**
values that fall within the scanning window.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **Total** option returns the
same results; however, this option interpolates the missing values that
fall outside of the edges of **Source layer**.

![](o367771.png){#f367771 .hgdalloutputslinkedgeomediatemplate
height="173" width="340" vspace="0" hspace="0" align="bottom"
border="0"}

Example: Find the total number of customers within a given distance of
each store location.

### Average {#average .heading3}

The **Result layer** data values are the average of the **Source layer**
values that fall within the scanning window.

![](o367772.png){#f367772 .hgdalloutputslinkedgeomediatemplate
height="171" width="338" vspace="0" hspace="0" align="bottom"
border="0"}

**Example 1**: Find the average age of customers within a given distance
of each store location.

**Example 2**: Smooth the results of an
[interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} command such as
**[IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"}**,
**[Ordinary
Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453
.jumptemplate target="_self"}**, or
**[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}**.

**Example 3**: Fill in small data gaps to create a continuous surface.

![](o367773.png){#f367773 .hgdalloutputslinkedgeomediatemplate
height="167" width="283" vspace="0" hspace="0" align="bottom"
border="0"}

### Maximum {#maximum .heading3}

The **Result layer** data values are the maximum (or highest) of the
**Source layer** values that fall within the scanning window.

![](o367774.png){#f367774 .hgdalloutputslinkedgeomediatemplate
height="173" width="333" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the highest concentration value of arsenic within
1000 meters of each water cell.

### Minimum {#minimum .heading3}

The **Result layer** data values are the minimum (or lowest) of the
**Source layer** values that fall within the scanning window.

![](o367775.png){#f367775 .hgdalloutputslinkedgeomediatemplate
height="170" width="331" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the lowest concentration value of arsenic within
1000 meters of each water cell.

### Median {#median .heading3}

The **Result layer** data values are the median of the **Source layer**
values that fall within the scanning window.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} In instances where there are an
even number of non-VOID values in the scanning window, the median is
taken as the lowest value closest to the center value.

![](o367776.png){#f367776 .hgdalloutputslinkedgeomediatemplate
height="162" width="335" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the median concentration value of arsenic within
a given distance of each water cell.

### Majority {#majority .heading3}

The **Result layer** data values are the largest, most common of the
**Source layer** values that fall within the scanning window.

![](o367777.png){#f367777 .hgdalloutputslinkedgeomediatemplate
height="174" width="337" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the most common type of vegetation within a given
distance of each water cell.

### Minority {#minority .heading3}

The **Result layer** data values are the largest, least common of the
**Source layer** values that fall within the scanning window.

![](o367778.png){#f367778 .hgdalloutputslinkedgeomediatemplate
height="172" width="333" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the least common type of vegetation within a
given distance of each water cell.

### Deviation {#deviation .heading3}

The **Result layer** data values are the average of the absolute value
of the deviation of the center cell from all non-VOID cell values in the
**Source layer** values that fall within the scanning window.

![](o367779.png){#f367779 .hgdalloutputslinkedgeomediatemplate
height="170" width="336" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the deviation value of each concentration of
arsenic within a given distance of each water cell. Essentially, this
shows the difference in arsenic concentrations within a given distance
of each water cell.

### Diversity {#diversity .heading3}

The **Result layer** data values are the diversity (or total number of
different values) of the **Source layer** values that fall within the
scanning window.

![](o367780.png){#f367780 .hgdalloutputslinkedgeomediatemplate
height="163" width="333" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the variety of heavy metals within a given
distance of each water cell.

### Density {#density .heading3}

The **Result layer** data values are the total number of non-VOID cells
of the **Source layer** values that fall within the scanning window.

![](o367781.png){#f367781 .hgdalloutputslinkedgeomediatemplate
height="164" width="277" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine \"hot spots\" or areas of high crime occurrence.

### Proportional {#proportional .heading3}

The **Result layer** data values are computed in three steps. First, the
number of cells in the scanning window that match the target cell in the
**Source layer** are counted. This count is divided by the total number
of non-VOID cells in the scanning window, then multiplied by 100.

![](o367782.png){#f367782 .hgdalloutputslinkedgeomediatemplate
height="173" width="332" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Characterize each sample site according to the proximity of
other sample sites to determine how typical each site is of its
neighborhood.

### Statistic Variance {#statistic-variance .heading3}

This statistic returns the sum of all the squared values divided by the
number of values in the window, minus the square of the mean of the
values.

### Statistic Standard Deviation {#statistic-standard-deviation .heading3}

This statistic returns the square root of the Variance statistic (i.e.,
the sum of all the squared values divided by the number of values in the
wondow, minus the square of the mean of the values).

### Statistic Percentile {#statistic-percentile .heading3}

This statistic returns a percentage value, based on a percentile (an
integer between 0 and 100) that the user defines in the Percentile
field.

The algorithm counts the samples in the scanning window, and stores the
number (n). Then, the value/frequency combinations are sorted into an
ordered list from lowest to highest (x). The user-defined percentile is
converted into a percentage value using the following formula: p' =
p\*n/100.

Finally, the algorithm walks through the ordered list, adding counts
until x\>p', and the value stored at that location is returned as the
value assigned to the centre cell in the scanning window.

[Local Scan](localscan-details.htm "Local Scan"){#h367603 .jumptemplate
target="_self"}

[Local Scan
Troubleshooting](localscan-errors.htm "Local Scan Troubleshooting"){#h367768
.jumptemplate target="_self"}
