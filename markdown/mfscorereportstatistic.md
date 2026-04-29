##### MFScoreReportStatistic Enumeration (Keigan Grid) {#t382443 .heading5}

The
[ScoreReportStatistic](scorestatistic.htm "ScoreStatistic Property (MFScore - Keigan Grid)"){#h385754
.jumptemplate target="_self"} property of the
[MFScoreReport](mfscore.htm "MFScore Object (Keigan Grid)"){#h384944
.jumptemplate target="_self"} object is of type MFScoreReportStatistic.
It specifies the type of statistic to be computed by the ScoreReport
operation. Statistics are computed for areas defined by the
[![](arrowright.gif){#i389242 .expandicon border="0"}map
zones](javascript:toggleBlock('389242') "Map Zone"){#h389242
.expandingblocktemplate target="_self"} of the map named by the ZoneMap
property, using data values from the corresponding cells of the map
named by the
[DataMap](sourcemap_kg_operationlibs_mfscoreobject_p.htm "SourceMap Property (MFScore - Keigan Grid)"){#h385752
.jumptemplate target="_self"} property.

::: {#d389242 .expandingblock style="display:none"}
A map zone is the set of all cells in a map having the same data value.
:::

Cells with value Void in the zone map result in output values of
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

*mfScoreReportAverage*

Computes the average (mean) data value for each zone.

*mfScoreReportDensity*

Counts the number of non-Void cells in each zone.

*mfScoreReportDiversity*

Counts the number of unique values in each zone.

*mfScoreReportMajority*

Determines the most common value in each zone. If there is a tie for
most common, the largest tying value is used.

*mfScoreReportMaximum*

Determines the largest value in each zone.

*mfScoreReportMedian*

Computes the median value in each zone.

*mfScoreReportMinimum*

Determines the smallest value in each zone.

*mfScoreReportMinority*

Determines the least common value in each zone. If there is a tie for
least common, the largest value is used.

*mfScoreReportTotal*

For each zone, computes the sum of the data values in that zone.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
