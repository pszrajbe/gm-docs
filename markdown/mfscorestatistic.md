##### MFScoreStatistic Enumeration (Keigan Grid) {#t382430 .heading5}

The
[ScoreStatistic](scorestatistic.htm "ScoreStatistic Property (MFScore - Keigan Grid)"){#h385754
.jumptemplate target="_self"} property of the
[MFScore](mfscore.htm "MFScore Object (Keigan Grid)"){#h384944
.jumptemplate target="_self"} object is of type MFScoreStatistic. It
specifies the type of statistic to be computed by the Score operation.
Statistics are computed for areas defined by the
[![](arrowright.gif){#i389242 .expandicon border="0"}map
zones](javascript:toggleBlock('389242') "Map Zone"){#h389242
.expandingblocktemplate target="_self"} of the map named by the
[ZoneMap](zonemap_kg_operationlibs_mfscoreobject_p.htm "ZoneMap Property (MFScore - Keigan Grid)"){#h385753
.jumptemplate target="_self"} property, using data values from the
corresponding cells of the map named by the
[SourceMap](sourcemap_kg_operationlibs_mfscoreobject_p.htm "SourceMap Property (MFScore - Keigan Grid)"){#h385752
.jumptemplate target="_self"} property. Unless otherwise noted, the
computed value is assigned to all cells of the zone in the output map.

::: {#d389242 .expandingblock style="display:none"}
A map zone is the set of all cells in a map having the same data value.
:::

Cells with value [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} in the zone map result in the
corresponding cells of the output map having value Void.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfScoreAverage*

Computes the average (mean) data value for each zone.

*mfScoreDensity*

Counts the number of non-Void cells in each zone.

*mfScoreDeviation*

For each cell, the result of subtracting the cell data value from the
zone average is assigned to the corresponding cell of the output map.

*mfScoreDiversity*

Counts the number of unique values in each zone.

*mfScoreMajority*

Determines the most common value in each zone. If there is a tie for
most common, the largest tying value is used.

*mfScoreMaximum*

Determines the largest value in each zone.

*mfScoreMedian*

Computes the median value in each zone.

*mfScoreMinimum*

Determines the smallest value in each zone.

*mfScoreMinority*

Determines the least common value in each zone. If there is a tie for
least common, the largest value is used.

*mfScoreOverlap*

The Overlap statistic is the average of two Proportional statistics (see
below.) First, Proportional statistics are computed using the zone and
data maps. Then, the zone map is taken as data, and the data map as
defining zones, and Proportional statistics are computed for that
configuration. Finally, the two sets of values are averaged.

*mfScorePercentile*

the value below which a specified percentage of the values in the zone
fall. This is given by the Percentile parameter, which can be entered
only when the Percentile statistic has been chosen.

*mfScoreProportional*

Within each zone, for each data value computes the percentage of the
total number of cells having that value, and assigns the percentage
value to the corresponding cells of the output map.

*mfScoreStandardDeviation*

The standard deviation of the values in the zone.

*mfScoreTotal*

For each zone, computes the sum of the data values in that zone.

*mfScoreVariance*

The variance of the values in the zone.

** **

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
