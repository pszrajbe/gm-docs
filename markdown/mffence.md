### MFFence Object (Keigan Grid) {#t382024 .heading3}

The MFFence object creates a map made up of Thiessen polygons (sometimes
called Voroni polygons). Thiessen polygons are constructed around sample
data points in such a way that each of the line segments making up the
polygon is equidistant from the data points on either side of it. One
useful result of this is that any point within a Thiessen polygon is
closer to that polygon\'s data point than to any other data point in the
set.

![](385141.gif){#f385141 .embeddedgiffiletemplate height="250"
width="448" vspace="0" hspace="0" align="bottom" border="0"}

Typically, the input map is made up of single, sparse cells, each cell
having a unique value and all other cells having the value
\"[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} .\" The polygons of the output
map are built around these points, with one polygon per point. The value
of the polygons can be equal to the value of the center data points, or,
when the FrameAreaOnly property is \"True,\" the polygon boundaries will
have value 1, the center data points will have the same value as in the
input map, and all other cells will have value \"Void .\"

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

To execute the Fence operation, the
[FrameAreaOnly](frameareaonly.htm "FrameAreaOnly Property (MFFence - Keigan Grid)"){#h385144
.jumptemplate target="_self"} and
[SurfaceMap](surfacemap_kg_operationlibs_mffenceobject_p.htm "SurfaceMap Property (MFFence - Keigan Grid)"){#h385145
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35301078 .heading2 fragmentid="900"}

- [[FrameAreaOnly](frameareaonly.htm "FrameAreaOnly Property (MFFence - Keigan Grid)"){#h385144_2
  .jumptemplate target="_self"}]{#p35301079}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mffenceobject_p.htm "ProgressIndicator Property (MFFence - Keigan Grid)"){#h385146
  .jumptemplate target="_self"}]{#p35301080}
- [[ResultMap](resultmap_kg_operationlibs_mffenceobject_p.htm "ResultMap Property (MFFence - Keigan Grid)"){#h385147
  .jumptemplate target="_self"}]{#p35301081}
- [[SurfaceMap](surfacemap_kg_operationlibs_mffenceobject_p.htm "SurfaceMap Property (MFFence - Keigan Grid)"){#h385145_2
  .jumptemplate target="_self"}]{#p35301082}

The properties of the MFFence object supply the following information
and controls:

- [Specify the way values are assigned to the polygons of the output
  map.]{#p35301084}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35301085}
- [Define the output map.]{#p35301086}
- [Specify the input map.]{#p35301087}

## Methods {#p35301088 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mffenceobject_m.htm "Execute Method (MFFence - Keigan Grid)"){#h385148
  .jumptemplate target="_self"}]{#p35301089}

The Execute method results in a new map created according to the
properties of the MFFence object.

## Remarks {#p35301091 .heading2 fragmentid="146480"}

The Fence operation is used when only a few, scattered data points are
available to characterize a study area. Examples of this type of data
include rain gauge stations, shopping malls, or specific industries. It
can also be used to determine regions of closest proximity, although the
MFSuperSpread object has more options for proximity determination.

Normally the property \"SurfaceMap\" is reserved for a specific type of
grid layer that represents a continuous surface such as a DEM. For this
object, consider the \"SurfaceMap\" property to mean the same as a
\"SourceMap\".

## Sample Form Layout and Code {#p35301094 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFFence object.

This form is an example interface for the object:

![](385142.gif){#f385142 .embeddedgiffiletemplate height="172"
width="442" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mffenceobject_m.htm "Execute Method (MFFence - Keigan Grid)"){#h385148_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35301099 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35301100 .preformatted-small fragmentid="1367788"}
'cboSurfaceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35301101 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35301102 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35301103 .preformatted-small fragmentid="1367830"}
Dim opFence As MFFence
```

``` {#p35301104 .preformatted-small fragmentid="1367831"}
Set opFence = New MFFence
```

``` {#p35301105 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35301106 .preformatted-small fragmentid="1367832"}
'set the source map property for the operation
```

``` {#p35301107 .preformatted-small fragmentid="1367833"}
Set opFence.SurfaceMap = m_MapLayers.Item(cboSurfaceMap.ListIndex + 1).Map
```

``` {#p35301108 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35301109 .preformatted-small fragmentid="1367834"}
'Set the frame areas only property
```

``` {#p35301110 .preformatted-small fragmentid="1367835"}
If chkFrameAreasOnly.value = 1 Then
```

``` {#p35301111 .preformatted-small fragmentid="1367836"}
    opFence.FrameAreaOnly = True
```

``` {#p35301112 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35301113 .preformatted-small fragmentid="1367837"}
    opFence.FrameAreaOnly = False
```

``` {#p35301114 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35301115 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35301116 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35301117 .preformatted-small fragmentid="1367838"}
opFence.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
