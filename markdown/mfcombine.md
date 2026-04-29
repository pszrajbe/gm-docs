### MFCombine Object (Keigan Grid) {#t381973 .heading3}

The MFCombine object creates a new map in which the cell values
represent unique combinations of the cell values of two or more input
maps. Legend text is created for the new map, with the legend entry
associated with each map zone listing the corresponding values of the
input maps and identifying the unique combination of input values that
produced the zone.

To execute the Combine operation the
[SourceMaps](sourcemaps_kg_operationlibs_mfcombineobject_p.htm "SourceMaps Property (MFCombine - Keigan Grid)"){#h385075
.jumptemplate target="_self"} property must be defined.

## Properties {#p35284801 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mfcombineobject_p.htm "ProgressIndicator Property (MFCombine - Keigan Grid)"){#h385076
  .jumptemplate target="_self"}]{#p35284802}
- [[ResultMap](resultmap_kg_operationlibs_mfcombineobject_p.htm "ResultMap Property (MFCombine - Keigan Grid)"){#h385077
  .jumptemplate target="_self"}]{#p35284803}
- [[SourceMaps](sourcemaps_kg_operationlibs_mfcombineobject_p.htm "SourceMaps Property (MFCombine - Keigan Grid)"){#h385075_2
  .jumptemplate target="_self"}]{#p35284804}

The properties of the MFCombine object provide the following information
and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35284806}
- [Define the output map.]{#p35284807}
- [Specify the input maps. A minimum of two input maps, and up to 20
  input maps, can be specified.]{#p35284808}

## Methods {#p35284809 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfcombineobject_m.htm "Execute Method (MFCombine - Keigan Grid)"){#h385078
  .jumptemplate target="_self"}]{#p35284810}

The Execute methods results in a new map being created according to the
properties of the MFCombine object.

## Remarks {#p35284812 .heading2 fragmentid="146480"}

The Combine operation could be used to determine where vendor sales
territories intersect, detect forest change over time, or locate either
common or uncommon combinations of zones occurring between maps.

## Sample Form Layout and Code {#p35284814 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFCombine object.

This form is an example interface for the object

![](385073.gif){#f385073 .embeddedgiffiletemplate height="227"
width="299" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfcombineobject_m.htm "Execute Method (MFCombine - Keigan Grid)"){#h385078_2
.jumptemplate target="_self"} method of the object. The code makes
reference\
to elements in the sample form found above.

``` {#p35284819 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35284820 .preformatted-small fragmentid="1366750"}
'cboMap is a control array of combo boxes populated with map names from the maplayers object
```

``` {#p35284821 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35284822 .preformatted-small fragmentid="1366751"}
'setup variables
```

``` {#p35284823 .preformatted-small fragmentid="1366752"}
Dim count As Integer
```

``` {#p35284824 .preformatted-small fragmentid="1366753"}
Dim mapNum As Long
```

``` {#p35284825 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35284826 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35284827 .preformatted-small fragmentid="1367393"}
Dim opCombine As MFCombine
```

``` {#p35284828 .preformatted-small fragmentid="1367394"}
Set opCombine = New MFCombine
```

``` {#p35284829 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35284830 .preformatted-small fragmentid="1367395"}
'Set map index variable
```

``` {#p35284831 .preformatted-small fragmentid="1367396"}
mapNum = 0
```

``` {#p35284832 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35284833 .preformatted-small fragmentid="1367397"}
'Add the first map into the source map property
```

``` {#p35284834 .preformatted-small fragmentid="1367398"}
opCombine.SourceMaps.Add m_MapLayers.Item(cboMap(1).ListIndex + 1).Map
```

``` {#p35284835 .preformatted-small fragmentid="1367399"}
mapNum = mapNum + 1
```

``` {#p35284836 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35284837 .preformatted-small fragmentid="1367400"}
'Add subsequent maps into the source map property
```

``` {#p35284838 .preformatted-small fragmentid="1367401"}
For count = 2 To 6
```

``` {#p35284839 .preformatted-small fragmentid="1367402"}
    If Not cboMap(count).Text = "(none)" Then
```

``` {#p35284840 .preformatted-small fragmentid="1367403"}
        'Set opCombine.SourceMap(mapNum) = m_MapLayers.Item(cboMap(count).ListIndex).Map
```

``` {#p35284841 .preformatted-small fragmentid="1367404"}
        opCombine.SourceMaps.Add m_MapLayers.Item(cboMap(count).ListIndex).Map
```

``` {#p35284842 .preformatted-small fragmentid="1367405"}
        mapNum = mapNum + 1
```

``` {#p35284843 .preformatted-small fragmentid="362335"}
    End If
```

``` {#p35284844 .preformatted-small fragmentid="1366765"}
Next count
```

``` {#p35284845 .preformatted-small fragmentid="1"}
```

``` {#p35284846 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35284847 .preformatted-small fragmentid="1366766"}
'run the operation
```

``` {#p35284848 .preformatted-small fragmentid="1367406"}
opCombine.Execute
```

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
