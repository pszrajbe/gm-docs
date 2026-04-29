### MFFc1 Object (Keigan Grid) {#t382736 .heading3}

The MFFc1 object is used to import map data in British Columbia Ministry
of Forestry FC1 format as either a graphic or raster layer.

## Properties {#p35394041 .heading2 fragmentid="900"}

- [[East](east_kg_translatorlibs_mffc1object_p.htm "East Property (MFFc1 - Keigan Grid)"){#h386209
  .jumptemplate target="_self"}]{#p35394042}
- [[FileName](filename_kg_translatorlibs_mffc1object_p.htm "FileName Property (MFFc1 - Keigan Grid)"){#h386210
  .jumptemplate target="_self"}]{#p35394043}
- [[GridSize](gridsize_kg_translatorlibs_mffc1object_p.htm "GridSize Property (MFFc1 - Keigan Grid)"){#h386211
  .jumptemplate target="_self"}]{#p35394044}
- [[Layer](layer_kg_translatorlibs_mffc1object_p.htm "Layer Property (MFFc1 - Keigan Grid)"){#h386212
  .jumptemplate target="_self"}]{#p35394045}
- [[North](north_kg_translatorlibs_mffc1object_p.htm "North Property (MFFc1 - Keigan Grid)"){#h386213
  .jumptemplate target="_self"}]{#p35394046}
- [[Objects](objects.htm "Objects Property (MFFc1 - Keigan Grid)"){#h386214
  .jumptemplate target="_self"}]{#p35394047}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mffc1object_p.htm "ProgressIndicator Property (MFDfx - Keigan Grid)"){#h386215
  .jumptemplate target="_self"}]{#p35394048}
- [[ResultGraphic](resultgraphic_kg_translatorlibs_mffc1object_p.htm "ResultGraphic Property (MFFc1 - Keigan Grid)"){#h386216
  .jumptemplate target="_self"}]{#p35394049}
- [[ResultMap](resultmap_kg_translatorlibs_mffc1object_p.htm "ResultMap Property (MFFc1 - Keigan Grid)"){#h386217
  .jumptemplate target="_self"}]{#p35394050}
- [[South](south_kg_translatorlibs_mffc1object_p.htm "South Property (MFFc1 - Keigan Grid)"){#h386218
  .jumptemplate target="_self"}]{#p35394051}
- [[West](west_kg_translatorlibs_mffc1object_p.htm "West Property (MFFc1 - Keigan Grid)"){#h386219
  .jumptemplate target="_self"}]{#p35394052}
- [[XOffset](xoffset_kg_translatorlibs_mffc1object_p.htm "XOffset Property (MFFc1 - Keigan Grid)"){#h386220
  .jumptemplate target="_self"}]{#p35394053}
- [[YOffset](yoffset_kg_translatorlibs_mffc1object_p.htm "YOffset Property (MFFc1 - Keigan Grid)"){#h386221
  .jumptemplate target="_self"}]{#p35394054}

The properties of the MFFc1 object provide the following information and
controls:

- [Specify the eastern extent of the file to be imported.]{#p35394056}
- [Give the file name of the file to be imported.]{#p35394057}
- [Specify the grid interval of an imported raster map and the cell
  reference coordinate interval of an imported graphic
  layer.]{#p35394058}
- [Specify the map layer to be imported.]{#p35394059}
- [Specify the northern extent of the file to be imported.]{#p35394060}
- [Specify the type of objects to be imported.]{#p35394061}
- [Indicate the computational progress of the import process and allow
  cancellation.]{#p35394062}
- [Define the resulting graphic layer.]{#p35394063}
- [Define the resulting raster layer.]{#p35394064}
- [Specify the southern extent of the file to be imported.]{#p35394065}
- [Specify the western extent of the file to be imported.]{#p35394066}
- [Supply corrective values to convert internal coordinate values to UTM
  meters.]{#p35394067}

## Methods {#p35394068 .heading2 fragmentid="58763"}

- [[GetCoordinatesRange](getcoordinatesrange_kg_translatorlibs_mffc1object_m.htm "GetCoordinatesRange Method (MFFc1 - Keigan Grid)"){#h386222
  .jumptemplate target="_self"}]{#p35394069}
- [[ImportGraphics](importgraphics_kg_translatorlibs_mffc1object_m.htm "ImportGraphics Method (MFFc1 - Keigan Grid)"){#h386223
  .jumptemplate target="_self"}]{#p35394070}
- [[ImportMap](importmap_kg_translatorlibs_mffc1object_m.htm "ImportMap Method (MFFc1 - Keigan Grid)"){#h386224
  .jumptemplate target="_self"}]{#p35394071}

The methods of the MFFc1 object provide the following controls and
information:

- [Return the coordinates defining the extent of the input
  map.]{#p35394073}
- [Produce a graphic map layer having the data content of the input map
  and the extent and coordinate system defined by the properties of the
  MFFc1 object.]{#p35394074}
- [Produce a raster map layer having the data content of the input map
  and the extent and coordinate system defined by the properties of the
  MFFc1 object.]{#p35394075}

## Remarks {#p35394076 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35394077 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFFc1 object.

This form is an example interface
[ImportMap](importmap_kg_translatorlibs_mffc1object_m.htm "ImportMap Method (MFFc1 - Keigan Grid)"){#h386224_2
.jumptemplate target="_self"} method of the object:

![](386207.gif){#f386207 .embeddedgiffiletemplate height="233"
width="475" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[ImportMap](importmap_kg_translatorlibs_mffc1object_m.htm "ImportMap Method (MFFc1 - Keigan Grid)"){#h386224_3
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35394082 .preformatted-small fragmentid="1370946"}
'create the translator object
```

``` {#p35394083 .preformatted-small fragmentid="1372060"}
Dim trFC1 As MFFC1
```

``` {#p35394084 .preformatted-small fragmentid="1372061"}
Set trFC1 = New MFFC1
```

``` {#p35394085 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394086 .preformatted-small fragmentid="1372062"}
'Set the Objects property
```

``` {#p35394087 .preformatted-small fragmentid="1372063"}
Select Case cboObject.ListIndex
```

``` {#p35394088 .preformatted-small fragmentid="1370953"}
    Case 0
```

``` {#p35394089 .preformatted-small fragmentid="1372064"}
        trFC1.Objects = mfFc1Labels
```

``` {#p35394090 .preformatted-small fragmentid="1370956"}
    Case 1
```

``` {#p35394091 .preformatted-small fragmentid="1372065"}
        trFC1.Objects = mfFc1Lines
```

``` {#p35394092 .preformatted-small fragmentid="1372066"}
    Case 2
```

``` {#p35394093 .preformatted-small fragmentid="1372067"}
        trFC1.Objects = mfFc1TextNodes
```

``` {#p35394094 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35394095 .preformatted-small fragmentid="12742"}
    
```

``` {#p35394096 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394097 .preformatted-small fragmentid="1372068"}
'set The Grid Size porperty
```

``` {#p35394098 .preformatted-small fragmentid="1372069"}
Set trFC1.GridSize = New MFDistance
```

``` {#p35394099 .preformatted-small fragmentid="1372070"}
If IsNumeric(txtGridSize) Then
```

``` {#p35394100 .preformatted-small fragmentid="1372071"}
    trFC1.GridSize.Magnitude = CDbl(txtGridSize) 'The magnitude of the grid size
```

``` {#p35394101 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394102 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394103 .preformatted-small fragmentid="1372072"}
'Set the units
```

``` {#p35394104 .preformatted-small fragmentid="1372073"}
Select Case cboUnits.ListIndex 
```

``` {#p35394105 .preformatted-small fragmentid="1370956"}
    Case 1
```

``` {#p35394106 .preformatted-small fragmentid="1372074"}
        trFC1.GridSize.units = mfMillimeters
```

``` {#p35394107 .preformatted-small fragmentid="1372066"}
    Case 2
```

``` {#p35394108 .preformatted-small fragmentid="1372075"}
        trFC1.GridSize.units = mfCentimeters
```

``` {#p35394109 .preformatted-small fragmentid="1372076"}
    Case 3
```

``` {#p35394110 .preformatted-small fragmentid="1372077"}
        trFC1.GridSize.units = mfMeters
```

``` {#p35394111 .preformatted-small fragmentid="1372078"}
    Case 4
```

``` {#p35394112 .preformatted-small fragmentid="1372079"}
        trFC1.GridSize.units = mfKilometers
```

``` {#p35394113 .preformatted-small fragmentid="1367370"}
    Case Else
```

``` {#p35394114 .preformatted-small fragmentid="1372080"}
        trFC1.GridSize.units = mfNone
```

``` {#p35394115 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35394116 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394117 .preformatted-small fragmentid="1372081"}
'Set the east property if the user has not pushed the scan for range button
```

``` {#p35394118 .preformatted-small fragmentid="1372082"}
If IsNull(trFC1.East) Then
```

``` {#p35394119 .preformatted-small fragmentid="1372083"}
    trFC1.East = CSng(txtEast)
```

``` {#p35394120 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394121 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394122 .preformatted-small fragmentid="1372084"}
'Set the west property if the user has not pushed the scan for range button
```

``` {#p35394123 .preformatted-small fragmentid="1372085"}
If IsNull(trFC1.West) Then
```

``` {#p35394124 .preformatted-small fragmentid="1372086"}
    trFC1.West = CSng(txtWest)
```

``` {#p35394125 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394126 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394127 .preformatted-small fragmentid="1372087"}
'Set the south property if the user has not pushed the scan for range button
```

``` {#p35394128 .preformatted-small fragmentid="1372088"}
If IsNull(trFC1.South) Then
```

``` {#p35394129 .preformatted-small fragmentid="1372089"}
    trFC1.South = CSng(txtSouth)
```

``` {#p35394130 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394131 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394132 .preformatted-small fragmentid="1372090"}
'Set the north property if the user has not pushed the scan for range button
```

``` {#p35394133 .preformatted-small fragmentid="1372091"}
If IsNull(trFC1.North) Then
```

``` {#p35394134 .preformatted-small fragmentid="1372092"}
    trFC1.North = CSng(txtNorth)
```

``` {#p35394135 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394136 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394137 .preformatted-small fragmentid="1372093"}
'Set the Layer property
```

``` {#p35394138 .preformatted-small fragmentid="1372094"}
trFC1.Layer = CInt(cboLayer.Text)
```

``` {#p35394139 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394140 .preformatted-small fragmentid="1370994"}
'run the translator operation
```

``` {#p35394141 .preformatted-small fragmentid="1372095"}
trFC1.ImportMap
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
