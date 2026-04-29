### MFMif Object (Keigan Grid) {#t382768 .heading3}

The MFMif object is used to import spatial and attribute data saved in
MapInfo Interchange Format (MIF/MID). MapInfo Interchange files occur in
pairs: a spatial data file with the extension .mif, and an attribute
data file with the extension .mid. The spatial data file contains
graphic objects (including size, shape, color, and location information)
and a coordinate system. The attribute file contains one or more types
of attribute data associated with the graphic objects. For example, the
spatial data file might contain the boundaries of the Canadian provinces
and territories and the attribute file might contain the names, the
populations, the average income, and so forth for the provinces and
territories.

The
[ImportMap](importmap_kg_translatorlibs_mfmifobject_m.htm "ImportMap Method (MFMif - Keigan Grid)"){#h386257
.jumptemplate target="_self"} method results in a raster map (an
[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} object) and a database table (a RecordSet object), with
the map zone values acting as indexes to the database table. The
ImportGraphics method results in a collection of vector graphic objects
(an
[MFGraphicsList](mfgraphiclist.htm "MFGraphicList Object (Keigan Grid)"){#h383379
.jumptemplate target="_self"} object) and a database table (a RecordSet
object) with the ID fields of the graphic objects acting as the keys to
the database table.

## Properties {#p35394647 .heading2 fragmentid="900"}

- [[Datum](datum.htm "Datum Property (MFMif - Keigan Grid)"){#h386258
  .jumptemplate target="_self"}]{#p35394648}
- [[DBRecords](dbrecords_kg_translatorlibs_mfmifobject_p.htm "DBRecords Property (MFMif - Keigan Grid)"){#h386259
  .jumptemplate target="_self"}]{#p35394649}
- [[East](east_kg_translatorlibs_mfmifobject_p.htm "East Property (MFMif - Keigan Grid)"){#h386260
  .jumptemplate target="_self"}]{#p35394650}
- [[FileName](filename_kg_translatorlibs_mfmifobject_p.htm "FileName Property (MFMif - Keigan Grid)"){#h386261
  .jumptemplate target="_self"}]{#p35394651}
- [[FrameRegionsOnly](frameregionsonly.htm "FrameRegionsOnly Property (MFMif - Keigan Grid)"){#h386262
  .jumptemplate target="_self"}]{#p35394652}
- [[GridSize](gridsize_kg_translatorlibs_mfmifobject_p.htm "GridSize Property (MFMif - Keigan Grid)"){#h386263
  .jumptemplate target="_self"}]{#p35394653}
- [[InputGraphic](inputgraphic.htm "InputGraphic Property (MFMif - Keigan Grid)"){#h386264
  .jumptemplate target="_self"}]{#p35394654}
- [[InputMap](inputmap.htm "InputMap Property (MFMif - Keigan Grid)"){#h386265
  .jumptemplate target="_self"}]{#p35394655}
- [[North](north_kg_translatorlibs_mfmifobject_p.htm "North Property (MFMif - Keigan Grid)"){#h386266
  .jumptemplate target="_self"}]{#p35394656}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfmifobject_p.htm "ProgressIndicator Property (MFMif - Keigan Grid)"){#h386267
  .jumptemplate target="_self"}]{#p35394657}
- [[ResultGraphic](resultgraphic_kg_translatorlibs_mfmifobject_p.htm "ResultGraphic Property (MFMif - Keigan Grid)"){#h386268
  .jumptemplate target="_self"}]{#p35394658}
- [[ResultMap](resultmap_kg_translatorlibs_mfmifobject_p.htm "ResultMap Property (MFMif - Keigan Grid)"){#h386269
  .jumptemplate target="_self"}]{#p35394659}
- [[SelectedGeometry](resultmap_kg_translatorlibs_mfmifobject_p.htm "ResultMap Property (MFMif - Keigan Grid)"){#h386269_2
  .jumptemplate target="_self"}]{#p35394660}
- [[South](south_kg_translatorlibs_mfmifobject_p.htm "South Property (MFMif - Keigan Grid)"){#h386270
  .jumptemplate target="_self"}]{#p35394661}
- [[West](west_kg_translatorlibs_mfmifobject_p.htm "West Property (MFMif - Keigan Grid)"){#h386271
  .jumptemplate target="_self"}]{#p35394662}

The properties of the MFMif object provide the following information and
controls:

- [Identify the geodetic datum referenced by the exported
  map.]{#p35394664}
- [Define a database table of attributes associated with the
  map.]{#p35394665}
- [Specify the eastern extent of the file to be imported.]{#p35394666}
- [Give the file name of the file to be imported.]{#p35394667}
- [Specify the grid interval of an imported raster map and the cell
  reference coordinate interval of an imported graphic
  layer.]{#p35394668}
- [Define a grahic map layer to be exported.]{#p35394669}
- [Define a raster map to be exported.]{#p35394670}
- [Specify the northern extent of the file to be imported.]{#p35394671}
- [Indicate the computational progress of the import process and allow
  cancellation.]{#p35394672}
- [Define the resulting graphic layer.]{#p35394673}
- [Define the resulting raster map.]{#p35394674}
- [Specify the map geometry that defines the coordinate space
  information of the exported file.]{#p35394675}
- [Specify the southern extent of the file to be imported.]{#p35394676}
- [Specify the western extent of the file to be imported.]{#p35394677}

## Methods {#p35394678 .heading2 fragmentid="58763"}

- [[ExportGraphics](exportgraphics_kg_translatorlibs_mfmifobject_m.htm "ExportGraphics Method (MFMif - Keigan Grid)"){#h386272
  .jumptemplate target="_self"}]{#p35394679}
- [[GetCoordinatesRange](getcoordinatesrange_kg_translatorlibs_mfmifobject_m.htm "GetCoordinatesRange Method (MFMif - Keigan Grid)"){#h386273
  .jumptemplate target="_self"}]{#p35394680}
- [[ImportGraphics](importgraphics_kg_translatorlibs_mfmifobject_m.htm "ImportGraphics Method (MFMif - Keigan Grid)"){#h386274
  .jumptemplate target="_self"}]{#p35394681}
- [[ImportMap](importmap_kg_translatorlibs_mfmifobject_m.htm "ImportMap Method (MFMif - Keigan Grid)"){#h386257_2
  .jumptemplate target="_self"}]{#p35394682}

The methods of the MFFc1 object provide the following controls and
information:

- [Produce a map in MapInfo Interchange format data content, extent and
  coordinate system defined by the properties of the MFMif
  object]{#p35394684}
- [Return the coordinates defining the extent of the input
  map.]{#p35394685}
- [Produce a graphic map layer having having data content, extent and
  coordinate system defined by the properties of the MFMif
  object.]{#p35394686}
- [Produce a raster map layer having data content, extent and coordinate
  system defined by the properties of the MFMif object.]{#p35394687}

## Remarks {#p35394688 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35394689 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFMif object.

This form is an example interface for the
[ImportMap](importmap_kg_translatorlibs_mfmifobject_m.htm "ImportMap Method (MFMif - Keigan Grid)"){#h386257_3
.jumptemplate target="_self"} method of the object:

![](386255.gif){#f386255 .embeddedgiffiletemplate height="225"
width="477" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[ImportMap](importmap_kg_translatorlibs_mfmifobject_m.htm "ImportMap Method (MFMif - Keigan Grid)"){#h386257_4
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35394694 .preformatted-small fragmentid="1370946"}
'create the translator object
```

``` {#p35394695 .preformatted-small fragmentid="1372112"}
Dim trMIF As MFMif
```

``` {#p35394696 .preformatted-small fragmentid="1372113"}
Set trMIF = New MFMif
```

``` {#p35394697 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394698 .preformatted-small fragmentid="1372114"}
'set the Grid Size porperty
```

``` {#p35394699 .preformatted-small fragmentid="1372115"}
Set trMIF.GridSize = New MFDistance
```

``` {#p35394700 .preformatted-small fragmentid="1372070"}
If IsNumeric(txtGridSize) Then
```

``` {#p35394701 .preformatted-small fragmentid="1372116"}
    trMIF.GridSize.Magnitude = CDbl(txtGridSize) 'The magnitude of the grid size
```

``` {#p35394702 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394703 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394704 .preformatted-small fragmentid="1372072"}
'Set the units
```

``` {#p35394705 .preformatted-small fragmentid="1372073"}
Select Case cboUnits.ListIndex 
```

``` {#p35394706 .preformatted-small fragmentid="1370956"}
    Case 1
```

``` {#p35394707 .preformatted-small fragmentid="1372117"}
        trMIF.GridSize.units = mfMillimeters
```

``` {#p35394708 .preformatted-small fragmentid="1372066"}
    Case 2
```

``` {#p35394709 .preformatted-small fragmentid="1372118"}
        trMIF.GridSize.units = mfCentimeters
```

``` {#p35394710 .preformatted-small fragmentid="1372076"}
    Case 3
```

``` {#p35394711 .preformatted-small fragmentid="1372119"}
        trMIF.GridSize.units = mfMeters
```

``` {#p35394712 .preformatted-small fragmentid="1372078"}
    Case 4
```

``` {#p35394713 .preformatted-small fragmentid="1372120"}
        trMIF.GridSize.units = mfKilometers
```

``` {#p35394714 .preformatted-small fragmentid="1367370"}
    Case Else
```

``` {#p35394715 .preformatted-small fragmentid="1372121"}
        trMIF.GridSize.units = mfNone
```

``` {#p35394716 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35394717 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394718 .preformatted-small fragmentid="1372081"}
'Set the east property if the user has not pushed the scan for range button
```

``` {#p35394719 .preformatted-small fragmentid="1372122"}
If IsNull(trMIF.East) Then
```

``` {#p35394720 .preformatted-small fragmentid="1372123"}
    trMIF.East = CSng(txtEast)
```

``` {#p35394721 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394722 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394723 .preformatted-small fragmentid="1372084"}
'Set the west property if the user has not pushed the scan for range button
```

``` {#p35394724 .preformatted-small fragmentid="1372124"}
If IsNull(trMIF.West) Then
```

``` {#p35394725 .preformatted-small fragmentid="1372125"}
    trMIF.West = CSng(txtWest)
```

``` {#p35394726 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394727 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394728 .preformatted-small fragmentid="1372087"}
'Set the south property if the user has not pushed the scan for range button
```

``` {#p35394729 .preformatted-small fragmentid="1372126"}
If IsNull(trMIF.South) Then
```

``` {#p35394730 .preformatted-small fragmentid="1372127"}
    trMIF.South = CSng(txtSouth)
```

``` {#p35394731 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394732 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394733 .preformatted-small fragmentid="1372090"}
'Set the north property if the user has not pushed the scan for range button
```

``` {#p35394734 .preformatted-small fragmentid="1372128"}
If IsNull(trMIF.North) Then
```

``` {#p35394735 .preformatted-small fragmentid="1372129"}
    trMIF.North = CSng(txtNorth)
```

``` {#p35394736 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394737 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394738 .preformatted-small fragmentid="1372130"}
'determine whether or not to ignore the last point of polylines
```

``` {#p35394739 .preformatted-small fragmentid="1372131"}
If chkFrame.value = 1 Then
```

``` {#p35394740 .preformatted-small fragmentid="1372132"}
    trMIF.FrameRegionsOnly = True
```

``` {#p35394741 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35394742 .preformatted-small fragmentid="1372133"}
    trMIF.FrameRegionsOnly = False
```

``` {#p35394743 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35394744 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394745 .preformatted-small fragmentid="1372134"}
'set the Attribute property
```

``` {#p35394746 .preformatted-small fragmentid="1372135"}
trMIF.AttributeSelected = CLng(cboAttribute.ListIndex)
```

``` {#p35394747 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35394748 .preformatted-small fragmentid="1370994"}
'run the translator operation
```

``` {#p35394749 .preformatted-small fragmentid="1372136"}
trMIF.ImportMap
```

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
