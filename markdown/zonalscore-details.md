#### Zonal Score {#t367224 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Statistical \>
Zonal Score.**

The **Zonal Score** command creates a grid layer of summary statistics
for geographic zones.

### Inputs {#inputs .heading3}

The command requires two input layers: a **Source layer** and a **Data
layer**.

The **Source layer** defines the geographical zones within which the
statistics are computed. The **Source layer** must be of
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} values. Examples of zones include
residential neighborhoods, zoning districts, agricultural fields, soil
types, climatic regions, species habitats, or census tract blocks.

The **Data layer** provides the data values used to compute the zonal
statistics. The **Data layer** data type can be either
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053_2
.jumptemplate target="_self"} or
[floating-poin](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"}t. For example, a **Source layer**
representing soil types might be used with **Data layers** showing
moisture content, contaminant concentrations, crop yields, land use, or
soil invertebrate population densities.

### Results {#results .heading3}

The values of the **Result layer** are the statistic, computed using the
values of the **Data layer**, for each zone defined by the **Source
layer**. When the **Diversity** or **Density** statistic is specified,
the **Result layer** will be of fixed type. When any other statistic is
specified, the **Result layer** will be the same type as the **Data
layer**.

### Details {#details .heading3}

The statistics that can be computed are (in the order in which they
appear in the drop-down list):

**Total**: the sum of all the values in the zone.

**Average**: the statistical mean of the non-VOID values in the zone.

**Maximum**: the largest data value in the zone.

**Minimum**: the smallest data value in the zone.

**Median**: the median of the data values in the zone.

**Majority**: the most commonly occurring data value in the zone. If
there is a tie, the largest tying value.

**Minority**: the least commonly occurring data value in the zone. If
there is a tie, the largest tying value.

**Deviation**: the difference between the cell value and the mean of the
values in the zone.

**Diversity**: the number of unique cell values in the zone.

**Density**: the number of non-VOID cells in the zone.

**Proportional**: the percentage of cells in the zone that have the same
value as the specific cell.

**Overlap**: the average of the proportional value (defined above), and
the value obtained when the proportional statistic is applied to the
data values of the **Source layer** within the regions defined by the
**Data layer**.

**Variance**: the variance of the values in the zone.

**Standard Deviation**: the standard deviation of the values in the
zone.

**Percentile**: the value below which a specified percentage of the
values in the zone fall. This is given by the **Percentile** parameter,
which can be entered only when the **Percentile** statistic has been
chosen.

[Zonal Score
Example](zonalscore-example.htm "Zonal Score Example"){#h367785
.jumptemplate target="_self"}

[Zonal Score
Troubleshooting](zonalscore-errors.htm "Zonal Score Troubleshooting"){#h367786
.jumptemplate target="_self"}
