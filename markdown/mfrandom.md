### MFRandom Object (Keigan Grid) {#t382343 .heading3}

The MFRandom object randomly samples the
non-[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} data values of the input map and
assigns them to the corresponding cells of the output map. The number of
sample points is specified by the PointCount property. The output map
has the same coverage, origin, orientation, and cell resolution as the
input map.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

In order to execute the Random operation, the
[PointCount](pointcount_kg_operationlibs_mfrandomobject_p.htm "PointCount Property (MFRandom - Keigan Grid)"){#h385624
.jumptemplate target="_self"} and
[SourceMap](sourcemap_kg_operationlibs_mfrandomobject_p.htm "SourceMap Property (MFRandom - Keigan Grid)"){#h385625
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35524609 .heading2 fragmentid="900"}

- [[PointCount](pointcount_kg_operationlibs_mfrandomobject_p.htm "PointCount Property (MFRandom - Keigan Grid)"){#h385624_2
  .jumptemplate target="_self"}]{#p35524610}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfrandomobject_p.htm "ProgressIndicator Property (MFRandom - Keigan Grid)"){#h385626
  .jumptemplate target="_self"}]{#p35524611}
- [[ResultMap](resultmap_kg_operationlibs_mfrandomobject_p.htm "ResultMap Property (MFRandom - Keigan Grid)"){#h385627
  .jumptemplate target="_self"}]{#p35524612}
- [[SourceMap](sourcemap_kg_operationlibs_mfrandomobject_p.htm "SourceMap Property (MFRandom - Keigan Grid)"){#h385625_2
  .jumptemplate target="_self"}]{#p35524613}

The properties of the MFRandom object provide the following information
and controls:

- [Specify the number of non-Void data points to select randomly from
  the input map.]{#p35524615}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35524616}
- [Identify the output map.]{#p35524617}
- [Identify the input map.]{#p35524618}

## Methods {#p35524619 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfrandomobject_m.htm "Execute Method (MFRandom - Keigan Grid)"){#h385628
  .jumptemplate target="_self"}]{#p35524620}

The Execute method results in a new map created according to the
properties of the MFRandom object.

## Remarks {#p35524622 .heading2 fragmentid="146480"}

The Random operation can be used to sample a continuous data set such as
a remote sensing image or density map in order to calculate area-based
statistics. It can also be used to reduce the size of a data set for use
with the Krige operation.

## Sample Form Layout and Code {#p35524624 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFRandom object.

This form is an example interface for the object:

![](385622.gif){#f385622 .embeddedgiffiletemplate height="195"
width="462" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfrandomobject_m.htm "Execute Method (MFRandom - Keigan Grid)"){#h385628_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35524629 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35524630 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35524631 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524632 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35524633 .preformatted-small fragmentid="1369368"}
Dim opRandom As MFRandom
```

``` {#p35524634 .preformatted-small fragmentid="1369369"}
Set opRandom = New MFRandom
```

``` {#p35524635 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524636 .preformatted-small fragmentid="1367791"}
'set the map property for the operation
```

``` {#p35524637 .preformatted-small fragmentid="1369370"}
Set opRandom.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35524638 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524639 .preformatted-small fragmentid="1369371"}
'Set the number of points to select for the operation
```

``` {#p35524640 .preformatted-small fragmentid="1369372"}
opRandom.PointCount = CLng(txtNumPoints.Text)
```

``` {#p35524641 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524642 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35524643 .preformatted-small fragmentid="1369373"}
opRandom.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
