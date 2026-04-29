### MFScore Object (Keigan Grid) {#t382428 .heading3}

The MFScore object creates a map of summary statistics based on the data
values of the map defined by the
[SourceMap](sourcemap_kg_operationlibs_mfscoreobject_p.htm "SourceMap Property (MFScore - Keigan Grid)"){#h385752
.jumptemplate target="_self"} property and the regions or zones defined
by the
[ZoneMap](zonemap_kg_operationlibs_mfscoreobject_p.htm "ZoneMap Property (MFScore - Keigan Grid)"){#h385753
.jumptemplate target="_self"} property. The data values within each
region are used to compute the statistic specified with the
[ScoreStatistic](scorestatistic.htm "ScoreStatistic Property (MFScore - Keigan Grid)"){#h385754
.jumptemplate target="_self"} property. The results of the computation
become the data values for that region in the output map.

The data map typically provides discrete measurement data applicable to
the units of the zone map. Examples include annual rainfall, soil
moisture, contaminant or resource concentrations, crop yields, land use,
or annual income.

Examples of regions include agricultural, landscape, geological, or
political units, postal code zones, and electoral districts.

## Properties {#p35347937 .heading2 fragmentid="900"}

- [[SourceMap](sourcemap_kg_operationlibs_mfscoreobject_p.htm "SourceMap Property (MFScore - Keigan Grid)"){#h385752_2
  .jumptemplate target="_self"}]{#p35347938}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfscoreobject_p.htm "ProgressIndicator Property (MFScore - Keigan Grid)"){#h385755
  .jumptemplate target="_self"}]{#p35347939}
- [[Percentile](percentile_kg_operationlibs_mfscoreobject_p.htm "Percentile Property (MFScore - Keigan Grid)"){#h385756
  .jumptemplate target="_self"}]{#p35347940}
- [[ResultMap](resultmap_kg_operationlibs_mfscoreobject_p.htm "ResultMap Property (MFScore - Keigan Grid)"){#h385757
  .jumptemplate target="_self"}]{#p35347941}
- [[ScoreStatistic](scorestatistic.htm "ScoreStatistic Property (MFScore - Keigan Grid)"){#h385754_2
  .jumptemplate target="_self"}]{#p35347942}
- [[ZoneMap](zonemap_kg_operationlibs_mfscoreobject_p.htm "ZoneMap Property (MFScore - Keigan Grid)"){#h385753_2
  .jumptemplate target="_self"}]{#p35347943}

The properties of the MFScore object provide the following information
and controls:

- [Identify the input map supplying the data values used in computing
  the summary statistics.]{#p35347945}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35347946}
- [Identify the results map.]{#p35347947}
- [Specify the statistic to be computed.]{#p35347948}
- [Specify the input map defining the zones or regions for which the
  statistics are computed.]{#p35347949}

## Methods {#p35347950 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfscoreobject_m.htm "Execute Method (MFScore - Keigan Grid)"){#h385758
  .jumptemplate target="_self"}]{#p35347951}

The Execute method results in a new map created according to the
properties of the MFScore object.

## Remarks {#p35347953 .heading2 fragmentid="146480"}

The
[Percentile](percentile_kg_operationlibs_mfscoreobject_p.htm "Percentile Property (MFScore - Keigan Grid)"){#h385756_2
.jumptemplate target="_self"} property is only required when the user
has specified the MFScorePercentile
[ScoreStatistic](scorestatistic.htm "ScoreStatistic Property (MFScore - Keigan Grid)"){#h385754_3
.jumptemplate target="_self"}.

## Sample Form Layout and Code {#p35347955 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFScore object.

This form is an example interface for the object:

![](385749.gif){#f385749 .embeddedgiffiletemplate height="342"
width="500" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfscoreobject_m.htm "Execute Method (MFScore - Keigan Grid)"){#h385758_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35347960 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35347961 .preformatted-small fragmentid="1369936"}
'cboZoneMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35347962 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35347963 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347964 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35347965 .preformatted-small fragmentid="1369937"}
Dim opScore As MFScore
```

``` {#p35347966 .preformatted-small fragmentid="1369938"}
Set opScore = New MFScore
```

``` {#p35347967 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347968 .preformatted-small fragmentid="1369939"}
'set the Zone map property for the operation
```

``` {#p35347969 .preformatted-small fragmentid="1369940"}
Set opScore.ZoneMap = m_MapLayers.Item(cboZoneMap.ListIndex + 1).Map
```

``` {#p35347970 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347971 .preformatted-small fragmentid="1369941"}
'Set the SourceMap Property for the operation
```

``` {#p35347972 .preformatted-small fragmentid="1369942"}
Set opScore.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35347973 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35347974 .preformatted-small fragmentid="1369893"}
'Set the statistical option
```

``` {#p35347975 .preformatted-small fragmentid="1368124"}
If optAverage.value = True Then
```

``` {#p35347976 .preformatted-small fragmentid="1369943"}
    opScore.ScoreStatistic = mfScoreAverage
```

``` {#p35347977 .preformatted-small fragmentid="1369895"}
ElseIf optDensity.value = True Then
```

``` {#p35347978 .preformatted-small fragmentid="1369944"}
    opScore.ScoreStatistic = mfScoreDensity
```

``` {#p35347979 .preformatted-small fragmentid="1369897"}
ElseIf optDeviation.value = True Then
```

``` {#p35347980 .preformatted-small fragmentid="1369945"}
    opScore.ScoreStatistic = mfScoreDeviation
```

``` {#p35347981 .preformatted-small fragmentid="1369899"}
ElseIf optDiversity.value = True Then
```

``` {#p35347982 .preformatted-small fragmentid="1369946"}
    opScore.ScoreStatistic = mfScoreDiversity
```

``` {#p35347983 .preformatted-small fragmentid="1369901"}
ElseIf optMajority.value = True Then
```

``` {#p35347984 .preformatted-small fragmentid="1369947"}
    opScore.ScoreStatistic = mfScoreMajority
```

``` {#p35347985 .preformatted-small fragmentid="1369903"}
ElseIf optMaximum.value = True Then
```

``` {#p35347986 .preformatted-small fragmentid="1369948"}
    opScore.ScoreStatistic = mfScoreMaximum
```

``` {#p35347987 .preformatted-small fragmentid="1369905"}
ElseIf optMedian.value = True Then
```

``` {#p35347988 .preformatted-small fragmentid="1369949"}
    opScore.ScoreStatistic = mfScoreMedian
```

``` {#p35347989 .preformatted-small fragmentid="1369907"}
ElseIf optMinimum.value = True Then
```

``` {#p35347990 .preformatted-small fragmentid="1369950"}
    opScore.ScoreStatistic = mfScoreMinimum
```

``` {#p35347991 .preformatted-small fragmentid="1369909"}
ElseIf optMinority.value = True Then
```

``` {#p35347992 .preformatted-small fragmentid="1369951"}
    opScore.ScoreStatistic = mfScoreMinority
```

``` {#p35347993 .preformatted-small fragmentid="1369952"}
ElseIf optOverlap.value = True Then
```

``` {#p35347994 .preformatted-small fragmentid="1369953"}
    opScore.ScoreStatistic = mfScoreOverlap
```

``` {#p35347995 .preformatted-small fragmentid="1369913"}
ElseIf optProportional.value = True Then
```

``` {#p35347996 .preformatted-small fragmentid="1369954"}
    opScore.ScoreStatistic = mfScoreProportional
```

``` {#p35347997 .preformatted-small fragmentid="1369915"}
ElseIf optTotal.value = True Then
```

``` {#p35347998 .preformatted-small fragmentid="1369955"}
    opScore.ScoreStatistic = mfScoreTotal
```

``` {#p35347999 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35348000 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35348001 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35348002 .preformatted-small fragmentid="1369956"}
opScore.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
