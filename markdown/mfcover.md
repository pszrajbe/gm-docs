### MFCover Object (Keigan Grid) {#t381981 .heading3}

The MFCover object creates a new map by effectively overlaying two or
more maps. The operation is analogous to placing maps, one on top of
another, on a light table, aligning them to a common coordinate system,
and creating a new map from the visible result. Within this analogy,
cells with data value \"[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} \" are \"transparent\" and all
other cells are \"opaque.\" Hence, the output map has all the non \"Void
\" values of the map on top of the stack, and cells that have value
\"Void \" in the top map take on the first encountered non \"Void \"
value of the maps beneath. Clearly, the order in which the maps are
stacked determines the results.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

Depending on the value of the
[Mosaic](mosaic.htm "Mosaic Property (MFCover - Keigan Grid)"){#h385085
.jumptemplate target="_self"} property, the output map dimensions are
either equivalent to the intersection of the input maps, or encompass
the union of the input maps.

To execute the Cover operation, the
[Mosaic](mosaic.htm "Mosaic Property (MFCover - Keigan Grid)"){#h385085_2
.jumptemplate target="_self"} and
[SourceMaps](sourcemaps_kg_operationlibs_mfcoverobject_p.htm "SourceMaps Property (MFCover - Keigan Grid)"){#h385086
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35286187 .heading2 fragmentid="900"}

- [[Mosaic](mosaic.htm "Mosaic Property (MFCover - Keigan Grid)"){#h385085_3
  .jumptemplate target="_self"}]{#p35286188}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfcoverobject_p.htm "ProgressIndicator Property (MFCover - Keigan Grid)"){#h385087
  .jumptemplate target="_self"}]{#p35286189}
- [[ResultMap](resultmap_kg_operationlibs_mfcoverobject_p.htm "ResultMap Property (MFCover - Keigan Grid)"){#h385088
  .jumptemplate target="_self"}]{#p35286190}
- [[SourceMaps](sourcemaps_kg_operationlibs_mfcoverobject_p.htm "SourceMaps Property (MFCover - Keigan Grid)"){#h385086_2
  .jumptemplate target="_self"}]{#p35286191}

The properties of the MFCover object provide the following information
and controls:

- [Specify that the dimensions of the output map such that it
  encompasses the union of all the input maps; in other words, that the
  output map is a mosaic of the input maps.]{#p35286193}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35286194}
- [Define the output map.]{#p35286195}
- [Specify the input maps.]{#p35286196}

## Methods {#p35286197 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfcoverobject_m.htm "Execute Method (MFCover - Keigan Grid)"){#h385089
  .jumptemplate target="_self"}]{#p35286198}

The Execute methods results in a new map being created according to the
properties of the MFCover object.

## Remarks {#p35286200 .heading2 fragmentid="146480"}

The Cover operation is used to create a composite image or to mosaic
maps and images into one continuous image.

## Sample Form Layout and Code {#p35286202 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFCover object.

This form is an example interface for the object

![](385083.gif){#f385083 .embeddedgiffiletemplate height="288"
width="403" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfcoverobject_m.htm "Execute Method (MFCover - Keigan Grid)"){#h385089_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35286207 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35286208 .preformatted-small fragmentid="1366750"}
'cboMap is a control array of combo boxes populated with map names from the maplayers object
```

``` {#p35286209 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35286210 .preformatted-small fragmentid="1366751"}
'setup variables
```

``` {#p35286211 .preformatted-small fragmentid="1366752"}
Dim count As Integer
```

``` {#p35286212 .preformatted-small fragmentid="1366753"}
Dim mapNum As Long
```

``` {#p35286213 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35286214 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35286215 .preformatted-small fragmentid="1367437"}
Dim opCover As MFCover
```

``` {#p35286216 .preformatted-small fragmentid="1367438"}
Set opCover = New MFCover
```

``` {#p35286217 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35286218 .preformatted-small fragmentid="1367439"}
'Add at least one map every time to the cover source map list from the maplayers object
```

``` {#p35286219 .preformatted-small fragmentid="1367440"}
opCover.SourceMaps.Add m_MapLayers.Item(cboMap(6).ListIndex + 1).Map
```

``` {#p35286220 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35286221 .preformatted-small fragmentid="1367441"}
'Add the remaining maps if they were chosen
```

``` {#p35286222 .preformatted-small fragmentid="1367442"}
For count = 5 To 1 Step -1
```

``` {#p35286223 .preformatted-small fragmentid="1367402"}
    If Not cboMap(count).Text = "(none)" Then
```

``` {#p35286224 .preformatted-small fragmentid="1367443"}
        opCover.SourceMaps.Add m_MapLayers.Item(cboMap(count).ListIndex).Map
```

``` {#p35286225 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35286226 .preformatted-small fragmentid="1366765"}
Next count
```

``` {#p35286227 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35286228 .preformatted-small fragmentid="1367444"}
'Set the mosaic property
```

``` {#p35286229 .preformatted-small fragmentid="1367445"}
IIf chkMosaic.value = 1, opCover.Mosaic = True, opCover.Mosaic = False
```

``` {#p35286230 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35286231 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35286232 .preformatted-small fragmentid="1367446"}
opCover.Execute
```

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
