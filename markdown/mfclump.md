### MFClump Object (Keigan Grid) {#t381964 .heading3}

The MFClump object identifies \"clumps\" of cells that have the same
value and that are geographically connected. \"Geographically
connected\" cells are defined as being within a specified distance of
each other. In the output map, each clump of cells is assigned a unique
value. Cells with value [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} are ignored.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

To execute the Clump operation, the
[Distance](distance.htm "Distance Property (MFClump - Keigan Grid)"){#h385063
.jumptemplate target="_self"} and
[SourceMap](sourcemap_kg_operationlibs_mfclumpobject_p.htm "SourceMap Property (MFClump - Keigan Grid)"){#h385064
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35520950 .heading2 fragmentid="900"}

- [[Distance](distance.htm "Distance Property (MFClump - Keigan Grid)"){#h385063_2
  .jumptemplate target="_self"}]{#p35520951}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfclumpobject_p.htm "ProgressIndicator Property (MFClump - Keigan Grid)"){#h385065
  .jumptemplate target="_self"}]{#p35520952}
- [[ResultMap](resultmap_kg_operationlibs_mfclumpobject_p.htm "ResultMap Property (MFClump - Keigan Grid)"){#h385066
  .jumptemplate target="_self"}]{#p35520953}
- [[SourceMap](sourcemap_kg_operationlibs_mfclumpobject_p.htm "SourceMap Property (MFClump - Keigan Grid)"){#h385064_2
  .jumptemplate target="_self"}]{#p35520954}

The properties of the MFClump object provide the following information
and controls:

- [Define the maximum distance between cells that are considered to be
  geographically connected.]{#p35520956}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35520957}
- [Define the output map.]{#p35520958}
- [Specify the input map.]{#p35520959}

## Methods {#p35520960 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfclumpobject_m.htm "Execute Method (MFClump - Keigan Grid)"){#h385067
  .jumptemplate target="_self"}]{#p35520961}

The Execute method results in a new map created according to the
properties of the MFClump object.

## Remarks {#p35520963 .heading2 fragmentid="146480"}

The Clump operation is commonly used with images showing fragmented data
points or areas. It is used to identify individual occurrences of
clusters of cells having the same value. It could, for instance, be used
to identify individual bodies of water in a map showing many such
bodies.

## Sample Form Layout and Code {#p35520965 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFClump object.

This form is an example interface for the object

![MFClump](389499.gif){#f389499 .embeddedgiffiletemplate height="134"
width="436" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[Execute](execute_kg_operationlibs_mfclumpobject_m.htm "Execute Method (MFClump - Keigan Grid)"){#h385067_2
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35520970 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35520971 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35520972 .preformatted-small fragmentid="1366754"}
'create the operation object
```

``` {#p35520973 .preformatted-small fragmentid="1367344"}
Dim opClump As MFClump   
```

``` {#p35520974 .preformatted-small fragmentid="1367345"}
Set opClump = New MFClump
```

``` {#p35520975 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35520976 .preformatted-small fragmentid="1367346"}
'Set the source map for the operation
```

``` {#p35520977 .preformatted-small fragmentid="1367347"}
Set opClump.SourceMap = m_MapLayers.Item(cboSourceMap.ListIndex + 1).Map
```

``` {#p35520978 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35520979 .preformatted-small fragmentid="1367348"}
'Create a MFDistance object used to set the Maximum distance of the clump
```

``` {#p35520980 .preformatted-small fragmentid="1367349"}
Dim objDistance As MFDistance
```

``` {#p35520981 .preformatted-small fragmentid="1367350"}
Set objDistance = New MFDistance
```

``` {#p35520982 .preformatted-small fragmentid="1367351"}
objDistance.Magnitude = CDbl(txtDistance.Text) 
```

``` {#p35520983 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35520984 .preformatted-small fragmentid="1367352"}
'Select the units for the clump
```

``` {#p35520985 .preformatted-small fragmentid="1367353"}
Select Case cboUnits
```

``` {#p35520986 .preformatted-small fragmentid="1367354"}
    Case "Cells"
```

``` {#p35520987 .preformatted-small fragmentid="1367355"}
        objDistance.units = mfNone
```

``` {#p35520988 .preformatted-small fragmentid="1367356"}
    Case "Inches"
```

``` {#p35520989 .preformatted-small fragmentid="1367357"}
        objDistance.units = mfInches
```

``` {#p35520990 .preformatted-small fragmentid="1367358"}
    Case "Feet"
```

``` {#p35520991 .preformatted-small fragmentid="1367359"}
        objDistance.units = mfFeet
```

``` {#p35520992 .preformatted-small fragmentid="1367360"}
    Case "Miles"
```

``` {#p35520993 .preformatted-small fragmentid="1367361"}
        objDistance.units = mfMiles
```

``` {#p35520994 .preformatted-small fragmentid="1367362"}
    Case "Millimeters"
```

``` {#p35520995 .preformatted-small fragmentid="1367363"}
        objDistance.units = mfMillimeters
```

``` {#p35520996 .preformatted-small fragmentid="1367364"}
    Case "Centimeters"
```

``` {#p35520997 .preformatted-small fragmentid="1367365"}
        objDistance.units = mfCentimeters
```

``` {#p35520998 .preformatted-small fragmentid="1367366"}
    Case "Meters"
```

``` {#p35520999 .preformatted-small fragmentid="1367367"}
        objDistance.units = mfMeters
```

``` {#p35521000 .preformatted-small fragmentid="1367368"}
    Case "Kilometers"
```

``` {#p35521001 .preformatted-small fragmentid="1367369"}
        objDistance.units = mfKilometers
```

``` {#p35521002 .preformatted-small fragmentid="1367370"}
    Case Else
```

``` {#p35521003 .preformatted-small fragmentid="1367355"}
        objDistance.units = mfNone
```

``` {#p35521004 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35521005 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35521006 .preformatted-small fragmentid="1367371"}
'Set the Maximum distance equal to the previously created MFDistance object
```

``` {#p35521007 .preformatted-small fragmentid="1367372"}
Set opClump.Distance = objDistance  
```

``` {#p35521008 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35521009 .preformatted-small fragmentid="1367373"}
'execute operation
```

``` {#p35521010 .preformatted-small fragmentid="1367374"}
opClump.Execute
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
