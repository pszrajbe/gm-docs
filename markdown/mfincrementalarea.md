### MFIncrementalArea Object (Keigan Grid) {#t382142 .heading3}

In a raster image, all features are represented by collections of square
cells. Determining the area of these features is a matter of counting
the number of cells making up the feature and multiplying that count by
the area of one cell. This representation is most useful when the cell
size is small relative to the size of the features represented. The
IncrementalArea operation infers a subcell boundary shape for area
features, using the same partitioning scheme used by the
[MFIncrementalPartition](mfincrementalpartition.htm "MFIncrementalPartition Object (Keigan Grid)"){#h384926
.jumptemplate target="_self"} object.

The MFIncrementalArea object uses as input a map of area features and
produces an output map in which cell values are equal to the area of the
cell based on partitioning. Optionally, a map of elevation data can be
specified, in which case the areas will include the vertical
information. Cells corresponding to cells with the value
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} in the input map have the value
Void in the output map.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

In order to execute the Incremental Area operation, the
[SourceMap](sourcemap_kg_operationlibs_mfincrementalareaobject_p.htm "SourceMap Property (MFIncrementalArea - Keigan Grid)"){#h385304
.jumptemplate target="_self"} property must be defined. The
[ElevationMap](elevationmap_kg_operationlibs_mfincrementalareaobject_p.htm "ElevationMap Property (MFIncrementalArea - Keigan Grid)"){#h385305
.jumptemplate target="_self"} property is optional.

## Properties {#p35311427 .heading2 fragmentid="900"}

- [[ElevationMap](elevationmap_kg_operationlibs_mfincrementalareaobject_p.htm "ElevationMap Property (MFIncrementalArea - Keigan Grid)"){#h385305_2
  .jumptemplate target="_self"}]{#p35311428}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfincrementalareaobject_p.htm "ProgressIndicator Property (MFIncrementalArea - Keigan Grid)"){#h385306
  .jumptemplate target="_self"}]{#p35311429}
- [[ResultMap](resultmap_kg_operationlibs_mfincrementalareaobject_p.htm "ResultMap Property (MFIncrementalArea - Keigan Grid)"){#h385307
  .jumptemplate target="_self"}]{#p35311430}
- [[SourceMap](sourcemap_kg_operationlibs_mfincrementalareaobject_p.htm "SourceMap Property (MFIncrementalArea - Keigan Grid)"){#h385304_2
  .jumptemplate target="_self"}]{#p35311431}

The properties of the MFIncrementalArea object provide the following
information and controls:

- [Specify a map of elevation data.]{#p35311433}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35311434}
- [Define the output map.]{#p35311435}
- [Specify the input map.]{#p35311436}

## Methods {#p35311437 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfincrementalareaobject_m.htm "Execute Method (MFincrementalArea - Keigan Grid)"){#h385308
  .jumptemplate target="_self"}]{#p35311438}

The Execute method results in a new map created according to the
properties of the MFIncrementalArea object.

## Remarks {#p35311440 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35311441 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFIncrementalArea object.

This form is an example interface for the object:

![](385302.gif){#f385302 .embeddedgiffiletemplate height="190"
width="469" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfincrementalareaobject_m.htm "Execute Method (MFincrementalArea - Keigan Grid)"){#h385308_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above. 

``` {#p35311446 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35311447 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35311448 .preformatted-small fragmentid="1368169"}
'cboElevationMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35311449 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35311450 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35311451 .preformatted-small fragmentid="1368170"}
Dim opIncrementalArea As MFIncrementalArea
```

``` {#p35311452 .preformatted-small fragmentid="1368171"}
Set opIncrementalArea = New MFIncrementalArea
```

``` {#p35311453 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35311454 .preformatted-small fragmentid="1367791"}
'set the map property for the operation
```

``` {#p35311455 .preformatted-small fragmentid="1368172"}
Set opIncrementalArea.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35311456 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35311457 .preformatted-small fragmentid="1368173"}
'Set the Elevation map Property if selected by user
```

``` {#p35311458 .preformatted-small fragmentid="1368174"}
If Not cboElevationMap.Text = "(none)" Then
```

``` {#p35311459 .preformatted-small fragmentid="1368175"}
    Set opIncrementalArea.ElevationMap = m_MapLayers.Item(cboElevationMap.ListIndex).Map
```

``` {#p35311460 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35311461 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35311462 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35311463 .preformatted-small fragmentid="1368176"}
opIncrementalArea.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
