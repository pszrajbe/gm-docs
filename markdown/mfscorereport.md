### MFScoreReport Object (Keigan Grid) {#t382441 .heading3}

The MFScoreReport object populates a database of summary statistics
based on the data values of the map defined by the DataMap property and
the regions or zones defined by the ZoneMap property. The data values
within each region are used to compute the statistic specified with the
ScoreReportStatistic property. This operation differs from most other
operations in that the result is a database, rather than a map.

The data map typically provides discrete measurement data applicable to
the units of the zone map. Examples include annual rainfall, soil
moisture, contaminant or resource concentrations, crop yields, land use,
or annual income.

Examples of regions include agricultural, landscape, geological, or
political units, postal code zones, and electoral districts.

## Properties {#p35348280 .heading2 fragmentid="900"}

- [[CrossTabRecords](crosstabrecords.htm "CrossTabRecords Property (MFScoreReport - Keigan Grid)"){#h385768
  .jumptemplate target="_self"}]{#p35348281}
- [[DataMap](datamap.htm "DataMap Property (MFScoreReport - Keigan Grid)"){#h385769
  .jumptemplate target="_self"}]{#p35348282}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfscorereportobject_p.htm "ProgressIndicator Property (MFScoreReport - Keigan Grid)"){#h385770
  .jumptemplate target="_self"}]{#p35348283}
- [[StatisticRecords](statisticrecords.htm "StatisticRecord Property (MFScoreReport - Keigan Grid)"){#h385771
  .jumptemplate target="_self"}]{#p35348284}
- [[ScoreReportStatistic](scorereportstatistic.htm "ScoreReportStatistic Property (MFScoreReport - Keigan Grid)"){#h385772
  .jumptemplate target="_self"}]{#p35348285}
- [[ZoneMap](zonemap_kg_operationlibs_mfscorereportobject_p.htm "ZoneMap Property (MFScoreReport - Keigan Grid)"){#h385773
  .jumptemplate target="_self"}]{#p35348286}

The properties of the MFScoreReport object provide the following
information and controls:

- [Define a record set of cross tabulated statistics.]{#p35348288}
- [Identify the input map supplying the data values used in computing
  the summary statistics.]{#p35348289}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35348290}
- [Define a record set of statistics computed for each map
  region.]{#p35348291}
- [Specify the statistic to be computed.]{#p35348292}
- [Specify the input map defining the zones or regions for which the
  statistics are computed.]{#p35348293}

## Methods {#p35348294 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfscorereportobject_m.htm "Execute Method (MFScoreReport - Keigan Grid)"){#h385774
  .jumptemplate target="_self"}]{#p35348295}

The Execute method results in a new map created according to the
properties of the MFScoreReport object.

## Remarks {#p35348297 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
