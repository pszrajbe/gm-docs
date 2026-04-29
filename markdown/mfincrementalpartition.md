### MFIncrementalPartition Object (Keigan Grid) {#t382177 .heading3}

In a raster image, all features are represented by collections of square
cells. When area features (e.g., bodies of water, voting districts, or
vegetation stands) are represented this way, the boundaries of the areas
are made up of a collection of square corners. This representation is
most useful when the cell size is small relative to the boundary
features represented.

The IncrementalPartition operation infers a subcell boundary shape for
area features. The corners of boundary cells are beveled or extended (or
not) based on the values of adjacent cells. The value of each cell is
compared with the values of the cells above, diagonally to the right and
above, and to the right, and a shape and new value are assigned based on
that comparison. The figure below shows the 15 possible configurations
and values used. (This figure is based on the one appearing in
*Geographic Information Systems and Cartographic Modeling*, by C. Dana
Tomlin, Prentice-Hall, Englewood Cliffs, NJ, 1990.)

![](385351.gif){#f385351 .embeddedgiffiletemplate height="497"
width="401" vspace="0" hspace="0" align="bottom" border="0"}

The MFIncrementalPartition object uses as input a map of area features
and produces an output map in which cell values range from 0 to 14 and
represent different boundary configurations. Cells corresponding to
cells with the value [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} in the input map have the value
Void in the output map.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

To execute the Incremental Partition operation, the
[SourceMap](sourcemap_kg_operationlibs_mfincrementalpartitionobject_p.htm "SourceMap Property (MFIncrementalPartition - Keigan Grid)"){#h385354
.jumptemplate target="_self"} property must be defined.

## Properties {#p35313750 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mfincrementalpartitionobject_p.htm "ProgressIndicator Property (MFIncrementalPartition - Keigan Grid)"){#h385355
  .jumptemplate target="_self"}]{#p35313751}
- [[ResultMap](resultmap_kg_operationlibs_mfincrementalpartitionobject_p.htm "ResultMap Property (MFIncrementalPartition - Keigan Grid)"){#h385356
  .jumptemplate target="_self"}]{#p35313752}
- [[SourceMap](sourcemap_kg_operationlibs_mfincrementalpartitionobject_p.htm "SourceMap Property (MFIncrementalPartition - Keigan Grid)"){#h385354_2
  .jumptemplate target="_self"}]{#p35313753}

The properties of the MFIncrementalPartition object provide the
following information and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35313755}
- [Define the output map.]{#p35313756}
- [Specify the input map.]{#p35313757}

## Methods {#p35313758 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfincrementalpartitionobject_m.htm "Execute Method (MFincrementalPartition - Keigan Grid)"){#h385357
  .jumptemplate target="_self"}]{#p35313759}

The Execute method results in a new map created according to the
properties of the MFIncrementalPartition object.

## Remarks {#p35313761 .heading2 fragmentid="146480"}

### Sample Form Layout and Code {#p35313762 .heading3 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFIncrementalPartition
object.

This form is an example interface for the object:

![](385352.gif){#f385352 .embeddedgiffiletemplate height="142"
width="451" vspace="0" hspace="0" align="bottom" border="0"}\
This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfincrementalpartitionobject_m.htm "Execute Method (MFincrementalPartition - Keigan Grid)"){#h385357_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35313766 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35313767 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35313768 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35313769 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35313770 .preformatted-small fragmentid="1368243"}
Dim opIncrementalPartition As MFIncrementalPartition
```

``` {#p35313771 .preformatted-small fragmentid="1368244"}
Set opIncrementalPartition = New MFIncrementalPartition
```

``` {#p35313772 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35313773 .preformatted-small fragmentid="1367791"}
'set the map property for the operation
```

``` {#p35313774 .preformatted-small fragmentid="1368245"}
Set opIncrementalPartition.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35313775 .preformatted-small fragmentid="1"}
```

``` {#p35313776 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35313777 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35313778 .preformatted-small fragmentid="1368246"}
opIncrementalPartition.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
