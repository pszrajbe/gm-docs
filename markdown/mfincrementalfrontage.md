### MFIncrementalFrontage Object (Keigan Grid) {#t382151 .heading3}

In a raster image, all features are represented by collections of square
cells. The boundaries of the areas consist of a collection of square
corners. The perimeter of an area represented this way can be much
larger than that of an area represented with a smooth boundary,
regardless of cell size. The IncrementalFrontage operation infers a
subcell boundary shape for area features, using the same partitioning
scheme used by the
[MFIncrementalPartition](mfincrementalpartition.htm "MFIncrementalPartition Object (Keigan Grid)"){#h384926
.jumptemplate target="_self"} object.

The MFIncrementalFrontage object uses as input a map of area features,
and produces an output map in which each cell value is equal to the
linear measurement contributed by that cell to the area perimeter, based
on partitioning. All cells making up the interior of the area feature
will have value \"0,\" because they do not contribute to the perimeter.

Optionally, a map of elevation data can be specified, in which case the
perimeter values will include a vertical component. Cells corresponding
to cells with the value Void in the input map have the value
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} in the output map.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

To execute the Incremental Frontage operation, the
[SourceMap](sourcemap_kg_operationlibs_mfincrementalfrontageobject_p.htm "SourceMap Property (MFIncrementalFrontage - Keigan Grid)"){#h385316
.jumptemplate target="_self"} property must be defined. The
[ElevationMap](elevationmap_kg_operationlibs_mfincrementalfrontageobject_p.htm "ElevationMap Property (MFIncrementalFrontage - Keigan Grid)"){#h385317
.jumptemplate target="_self"} property is optional.

## Properties {#p35524414 .heading2 fragmentid="900"}

- [[ElevationMap](elevationmap_kg_operationlibs_mfincrementalfrontageobject_p.htm "ElevationMap Property (MFIncrementalFrontage - Keigan Grid)"){#h385317_2
  .jumptemplate target="_self"}]{#p35524415}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfincrementalfrontageobject_p.htm "ProgressIndicator Property (MFIncrementalFrontage - Keigan Grid)"){#h385318
  .jumptemplate target="_self"}]{#p35524416}
- [[ResultMap](resultmap_kg_operationlibs_mfincrementalfrontageobject_p.htm "ResultMap Property (MFIncrementalFrontage - Keigan Grid)"){#h385319
  .jumptemplate target="_self"}]{#p35524417}
- [[SourceMap](sourcemap_kg_operationlibs_mfincrementalfrontageobject_p.htm "SourceMap Property (MFIncrementalFrontage - Keigan Grid)"){#h385316_2
  .jumptemplate target="_self"}]{#p35524418}

The properties of the MFIncrementalFrontage object provide the following
information and controls:

- [Specify a map of elevation data.]{#p35524420}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35524421}
- [Define the output map.]{#p35524422}
- [Specify the input map.]{#p35524423}

## Methods {#p35524424 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfincrementalfrontageobject_m.htm "Execute Method (MFincrementalFrontage - Keigan Grid)"){#h385320
  .jumptemplate target="_self"}]{#p35524425}

The Execute method results in a new map created according to the
properties of the MFIncrementalFrontage object.

## Remarks {#p35524427 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35524428 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFIncrementalFrontage
object.

This form is an example interface for the object:

![](385314.gif){#f385314 .embeddedgiffiletemplate height="192"
width="468" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfincrementalfrontageobject_m.htm "Execute Method (MFincrementalFrontage - Keigan Grid)"){#h385320_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35524433 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35524434 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35524435 .preformatted-small fragmentid="1368169"}
'cboElevationMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35524436 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524437 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35524438 .preformatted-small fragmentid="1368186"}
Dim opIncrementalFrontage As MFIncrementalFrontage
```

``` {#p35524439 .preformatted-small fragmentid="1368187"}
Set opIncrementalFrontage = New MFIncrementalFrontage
```

``` {#p35524440 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524441 .preformatted-small fragmentid="1367791"}
'set the map property for the operation
```

``` {#p35524442 .preformatted-small fragmentid="1368188"}
Set opIncrementalFrontage.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35524443 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524444 .preformatted-small fragmentid="1368173"}
'Set the Elevation map Property if selected by user
```

``` {#p35524445 .preformatted-small fragmentid="1368174"}
If Not cboElevationMap.Text = "(none)" Then
```

``` {#p35524446 .preformatted-small fragmentid="1368189"}
    Set opIncrementalFrontage.ElevationMap = m_MapLayers.Item(cboElevationMap.ListIndex).Map
```

``` {#p35524447 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35524448 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35524449 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35524450 .preformatted-small fragmentid="1368190"}
opIncrementalFrontage.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
