##### Zonal Score Example {#t367226 .heading5}

The **Zonal Score** command can compute twelve possible statistics.

### Average {#average .heading3}

The **Result layer** data values are the mean of the **Data layer** data
values in each zone defined by the **Source layer**.

![](o367787.png){#f367787 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the average natural gas consumption within each
zip code area.

### Density {#density .heading3}

The **Result layer** data values are equal to the number of **Data
layer** cells having non-VOID values in each zone defined by the
**Source layer**.

![](o367788.png){#f367788 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the density of placer deposits by watershed.

### Deviation {#deviation .heading3}

The **Result layer** data values are the deviation of each cell from the
average in each zone defined by the **Source layer**.

The **Result layer** data values are computed in two steps. First, the
mean data value is calculated for each zone as defined by the **Source
layer**. Then the value of each **Data layer** cell is subtracted from
the relevant zone average, and the result assigned to the corresponding
cell of the **Result layer**.

![](o367789.png){#f367789 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Evaluate the efficiency and uniformity of fertilizer
application methods based on fertilizer residue concentrations by field.

### Diversity {#diversity .heading3}

The **Result layer** data values are equal to the number of unique
**Data layer** data values in each zone defined by the **Source layer**.

![](o367790.png){#f367790 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine how demographically uniform or variable each
neighborhood is.

### Majority {#majority .heading3}

The **Result layer** data values are equal to the most-commonly
occurring **Data layer** data values in each zone defined by the
**Source layer**. When there is a tie, the highest value is used.

![](o367791.png){#f367791 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Identify the most-commonly purchased make of car within
each neighborhood in the Study Area.

### Maximum {#maximum .heading3}

The **Result layer** data values are equal to the maximum of the **Data
layer** data values in each zone defined by the **Source layer**.

![](o367792.png){#f367792 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the maximum number of break-ins per city block in
each neighborhood.

### Median {#median .heading3}

The **Result layer** data values are the median of the **Data layer**
data values in each zone defined by the **Source layer**.

![](o367793.png){#f367793 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Determine the \"middle\" value of ordinal data.

### Minimum {#minimum .heading3}

The **Result layer** data values are equal to the minimum of the **Data
layer** data values in each zone defined by the **Source layer**.

![](o367794.png){#f367794 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Identify the minimum crop yield per square meter for each
field in the Study Area.

### Minority {#minority .heading3}

The **Result layer** data values are equal to the least-commonly
occurring **Data layer** data values in each zone defined by the
**Source layer**. When there is a tie, the highest value is used.

![](o367795.png){#f367795 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Identify the least common species of tree by forest
management unit.

### Overlap {#overlap .heading3}

The **Result layer** data values are the percentage of self-similar
cells in each zone defined by the **Source layer**.

The **Overlap** statistic is computed in three steps. First, for each
cell of the **Data layer**, the percentage of cells in the same zone (as
defined by the **Source layer**) having the same data value is computed.
Then the function of the input layers is reversed and for each cell of
the **Source layer**, the percentage of cells in the same zone (as
defined by the **Data layer**) having the same data value is computed.
Finally, the two percentages are averaged and the value assigned to the
corresponding cell of the **Result layer**.

![](o367796.png){#f367796 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Compare two grid layers without the use of formal
statistical analysis. The Overlap statistic can be used to identify
anomalies in combinations of vegetation and elevation, or slope and soil
type, or land value and proximity to water, or income and education
level. Anomalies manifest as areas of the **Result layer** with very low
values.

### Proportional {#proportional .heading3}

For each cell of the **Data layer**, the percentage of cells in the same
zone with the same data value is computed and assigned to the
corresponding cell of the **Result layer**.

![](o367797.png){#f367797 .hgdalloutputslinkedgeomediatemplate
height="189" width="320" vspace="0" hspace="0" align="bottom"
border="0"}

**Example**: Identify areas of anomalous vegetation within soil type
zones.

### Total {#total .heading3}

The **Result layer** data values are the sum of the **Data layer** data
values in each zone defined by the **Source layer**.

### ![](o367798.png){#f367798 .hgdalloutputslinkedgeomediatemplate height="189" width="320" vspace="0" hspace="0" align="bottom" border="0"} {#section .heading3}

**Example**: Find the total number of single-family dwellings in each
municipal planning district.

### Statistic Variance {#statistic-variance .heading3}

This statistic returns the sum of all the squared values divided by the
number of values in the zone, minus the square of the mean of the
values.

### Statistic Standard Deviation {#statistic-standard-deviation .heading3}

This statistic returns the square root of the Variance statistic (i.e.,
the sum of all the squared values divided by the number of values in the
zone, minus the square of the mean of the values).

### Statistic Percentile {#statistic-percentile .heading3}

This statistic returns a percentage value, based on a percentile (an
integer between 0 and 100) that the user defines in the Percentile
field.

The algorithm counts the samples in the zone, and stores the number (n).
Then, the value/frequency combinations are sorted into an ordered list
from lowest to highest (x). The user-defined percentile is converted
into a percentage value using the following formula: p' = p\*n/100.

Finally, the algorithm walks through the ordered list, adding counts
until x\>p', and the value stored at that location is returned as the
value assigned to the centre cell in the zone.

[Zonal Score](zonalscore-details.htm "Zonal Score"){#h367799
.jumptemplate target="_self"}

[Zonal Score -
Troubleshooting](zonalscore-errors.htm "Zonal Score Troubleshooting"){#h367786
.jumptemplate target="_self"}
