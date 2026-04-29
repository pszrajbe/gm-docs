### MFIncrementalLinkage Object (Keigan Grid) {#t382169 .heading3}

In raster images, linear features are represented by sequences of square
cells. One way to infer the properties of such features is to assume
that they can be approximated by a sequence of straight line segments
through the centers of the component cells.

![](385338.gif){#f385338 .embeddedgiffiletemplate height="186"
width="315" vspace="0" hspace="0" align="bottom" border="0"}

At a subcell level, the shape of the linear feature at any given cell is
defined by the presence or absence of a line segment connecting the
center of the cell to the center of any adjacent cell. Most of these
linkages are unambiguous; however, if the feature includes cells that
have both lateral and diagonal neighbors, the potential exists for
multiple connections. In that case, the lateral connection will always
take precedence over the diagonal one:

![](385339.gif){#f385339 .embeddedgiffiletemplate height="88"
width="166" vspace="0" hspace="0" align="bottom" border="0"}

Given this rule, there are 47 different linkages that can occur in a
cell:. (This figure is based on the one appearing in *Geographic
Information Systems and Cartographic Modeling*, by C. Dana Tomlin,
Prentice-Hall, Englewood Cliffs, NJ, 1990.)

![](385340.gif){#f385340 .embeddedgiffiletemplate height="534"
width="440" vspace="0" hspace="0" align="bottom" border="0"}

The MFIncrementalLinkage object uses as input a map of linear features
and creates an output map in which each cell has a value indicating the
type of linkage occurring there, using the scheme shown in the figure
above. Any cell of the input map having value
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} will result in the corresponding
cell of the output map having the value Void.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

To execute the Incremental Linkage operation, the
[SourceMap](sourcemap_kg_operationlibs_mfincrementallinkageobject_p.htm "SourceMap Property (MFIncrementalLinkage - Keigan Grid)"){#h385343
.jumptemplate target="_self"} property must be defined.

## Properties {#p35312909 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mfincrementallinkageobject_p.htm "ProgressIndicator Property (MFIncrementalLinkage - Keigan Grid)"){#h385344
  .jumptemplate target="_self"}]{#p35312910}
- [[ResultMap](resultmap_kg_operationlibs_mfincrementallinkageobject_p.htm "ResultMap Property (MFIncrementalLinkage - Keigan Grid)"){#h385345
  .jumptemplate target="_self"}]{#p35312911}
- [[SourceMap](sourcemap_kg_operationlibs_mfincrementallinkageobject_p.htm "SourceMap Property (MFIncrementalLinkage - Keigan Grid)"){#h385343_2
  .jumptemplate target="_self"}]{#p35312912}

The properties of the MFIncrementalLinkage object provide the following
information and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35312914}
- [Define the output map.]{#p35312915}
- [Specify the input map.]{#p35312916}

## Methods {#p35312917 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfincrementallinkageobject_m.htm "Execute Method (MFIncrementalLinkage - Keigan Grid)"){#h385346
  .jumptemplate target="_self"}]{#p35312918}

The Execute method results in a new map created according to the
properties of the MFIncrementalPartition object.

## Remarks {#p35312920 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35312921 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFIncrementalLinkage object.

This form is an example interface for the object:

![](385341.gif){#f385341 .embeddedgiffiletemplate height="143"
width="451" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfincrementallinkageobject_m.htm "Execute Method (MFIncrementalLinkage - Keigan Grid)"){#h385346_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35312926 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35312927 .preformatted-small fragmentid="1368217"}
'm_MapLayers is a mapview opbject holding a collection of map layers
```

``` {#p35312928 .preformatted-small fragmentid="1368168"}
'cboSourceMap is a combo box populated with map names from the m_MapLayers object
```

``` {#p35312929 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35312930 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35312931 .preformatted-small fragmentid="1368218"}
Dim opIncrementalLinkage As MFIncrementalLinkage
```

``` {#p35312932 .preformatted-small fragmentid="1368219"}
Set opIncrementalLinkage = New MFIncrementalLinkage
```

``` {#p35312933 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35312934 .preformatted-small fragmentid="1367791"}
'set the map property for the operation
```

``` {#p35312935 .preformatted-small fragmentid="1368220"}
Set opIncrementalLinkage.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35312936 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35312937 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35312938 .preformatted-small fragmentid="1368221"}
opIncrementalLinkage.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
