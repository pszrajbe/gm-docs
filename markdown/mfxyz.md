### MFXyz Object (Keigan Grid) {#t382888 .heading3}

The MFXyz object translates between files in .mfm format and spatial
point data recorded as a tab-delimited text file with extension .xyz.
Each line of the .xyz file represents a single data point or map cell
and has three values: X and Y coordinates, and a Z data value. The
coordinate values can be row/column, latitude/longitude, UTM meters, or
from a user-defined coordinate system. The data values can be either
fixed-point or floating-point numbers.

In order to translate from .xyz to .mfm format using the
[ImportMap](importmap_kg_translatorlibs_mfxyzobject_m.htm "ImportMap Method (MFXyz - Keigan Grid)"){#h386434
.jumptemplate target="_self"} method, the
[Collision](collision_kg_translatorlibs_mfxyzobject_p.htm "Collision Property (MFXyz - Keigan Grid)"){#h386435
.jumptemplate target="_self"},
[FileName](filename_kg_translatorlibs_mfxyzobject_p.htm "FileName Property (MFXyz - Keigan Grid)"){#h386436
.jumptemplate target="_self"},
[GridSize](gridsize_kg_translatorlibs_mfxyzobject_p.htm "GridSize Property (MFXyz - Keigan Grid)"){#h386437
.jumptemplate target="_self"},
[Origin](origin_kg_translatorlibs_mfxyzobject_p.htm "Origin Property (MFXyz - Keigan Grid)"){#h386438
.jumptemplate target="_self"},
[East](east_kg_translatorlibs_mfxyzobject_p.htm "East Property (MFXyz - Keigan Grid)"){#h386439
.jumptemplate target="_self"},
[West](west_kg_translatorlibs_mfxyzobject_p.htm "West Property (MFXyz - Keigan Grid)"){#h386440
.jumptemplate target="_self"},
[North](north_kg_translatorlibs_mfxyzobject_p.htm "North Property (MFXyz - Keigan Grid)"){#h386441
.jumptemplate target="_self"}, and
[South](south_kg_translatorlibs_mfxyzobject_p.htm "South Property (MFXyz - Keigan Grid)"){#h386442
.jumptemplate target="_self"} properties must be defined. The
[GeometryName](geometryname_kg_translatorlibs_mfxyzobject_p.htm "GeometryName Property (MFXyz - Keigan Grid)"){#h386443
.jumptemplate target="_self"} property is optional.

In order to translate from .mfm to .xyz format using the
[ExportMap](exportmap_kg_translatorlibs_mfxyzobject_m.htm "ExportMap Method (MFXyz - Keigan Grid)"){#h386444
.jumptemplate target="_self"} method, the
[CoordinateSystem](coordinatesystem_kg_translatorlibs_mfxyzobject_p.htm "CoordinateSystem Property (MFXyz - Keigan Grid)"){#h386445
.jumptemplate target="_self"} and
[SourceMap](sourcemap_kg_translatorlibs_mfxyzobject_p.htm "SourceMap Property (MFXyz - Keigan Grid)"){#h386446
.jumptemplate target="_self"} properties must be defined.

## Properties {#p35428550 .heading2 fragmentid="900"}

- [[Collision](collision_kg_translatorlibs_mfxyzobject_p.htm "Collision Property (MFXyz - Keigan Grid)"){#h386435_2
  .jumptemplate target="_self"}]{#p35428551}
- [[CoordinateSystem](coordinatesystem_kg_translatorlibs_mfxyzobject_p.htm "CoordinateSystem Property (MFXyz - Keigan Grid)"){#h386445_2
  .jumptemplate target="_self"}]{#p35428552}
- [[East](east_kg_translatorlibs_mfxyzobject_p.htm "East Property (MFXyz - Keigan Grid)"){#h386439_2
  .jumptemplate target="_self"}]{#p35428553}
- [[FileName](filename_kg_translatorlibs_mfxyzobject_p.htm "FileName Property (MFXyz - Keigan Grid)"){#h386436_2
  .jumptemplate target="_self"}]{#p35428554}
- [[GeometryName](geometryname_kg_translatorlibs_mfxyzobject_p.htm "GeometryName Property (MFXyz - Keigan Grid)"){#h386443_2
  .jumptemplate target="_self"}]{#p35428555}
- [[GridSize](gridsize_kg_translatorlibs_mfxyzobject_p.htm "GridSize Property (MFXyz - Keigan Grid)"){#h386437_2
  .jumptemplate target="_self"}]{#p35428556}
- [[North](north_kg_translatorlibs_mfxyzobject_p.htm "North Property (MFXyz - Keigan Grid)"){#h386441_2
  .jumptemplate target="_self"}]{#p35428557}
- [[Origin](origin_kg_translatorlibs_mfxyzobject_p.htm "Origin Property (MFXyz - Keigan Grid)"){#h386438_2
  .jumptemplate target="_self"}]{#p35428558}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfxyzobject_p.htm "ProgressIndicator Property (MFXyz - Keigan Grid)"){#h386447
  .jumptemplate target="_self"}]{#p35428559}
- [[ResultMap](resultmap_kg_translatorlibs_mfxyzobject_p.htm "ResultMap Property (MFXyz - Keigan Grid)"){#h386448
  .jumptemplate target="_self"}]{#p35428560}
- [[SourceMap](sourcemap_kg_translatorlibs_mfxyzobject_p.htm "SourceMap Property (MFXyz - Keigan Grid)"){#h386446_2
  .jumptemplate target="_self"}]{#p35428561}
- [[South](south_kg_translatorlibs_mfxyzobject_p.htm "South Property (MFXyz - Keigan Grid)"){#h386442_2
  .jumptemplate target="_self"}]{#p35428562}
- [[West](west_kg_translatorlibs_mfxyzobject_p.htm "West Property (MFXyz - Keigan Grid)"){#h386440_2
  .jumptemplate target="_self"}]{#p35428563}

The properties of the MFXyz object provide the following information and
controls:

- [Provide a rule for determining the output map cell data value in
  cases when the .xyz file lists more than one Z value for a given X/Y
  pair.]{#p35428565}
- [Specify the map geometry associated with the .mfm map file being
  translated to .xyz format.]{#p35428566}
- [Specify the easternmost coordinate of the .xyz data being
  imported.]{#p35428567}
- [Name the .xyz data file being imported]{#p35428568}
- [Name the map geometry associated with an ..mfm file resulting from
  importing an .xyz file.]{#p35428569}
- [Specify the cell resolution of the .mfm output map.]{#p35428570}
- [Specify the northernmost coordinate of the .xyz data being
  imported.]{#p35428571}
- [Specify whether the origin of the input .xyz file is the upper or
  lower left corner.]{#p35428572}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35428573}
- [Identify the output map.]{#p35428574}
- [Identify the .mfm map to be exported.]{#p35428575}
- [Specify the southernmost coordinate of the .xyz data being
  imported.]{#p35428576}
- [Specify the westernmost coordinate of the .xyz data being
  imported.]{#p35428577}

## Methods {#p35428578 .heading2 fragmentid="58763"}

- [[ExportMap](exportmap_kg_translatorlibs_mfxyzobject_m.htm "ExportMap Method (MFXyz - Keigan Grid)"){#h386444_2
  .jumptemplate target="_self"}]{#p35428579}
- [[GetCoordinatesRange](getcoordinatesrange_kg_translatorlibs_mfxyzobject_m.htm "GetCoordinatesRange Method (MFXyz - Keigan Grid)"){#h386449
  .jumptemplate target="_self"}]{#p35428580}
- [[ImportMap](importmap_kg_translatorlibs_mfxyzobject_m.htm "ImportMap Method (MFXyz - Keigan Grid)"){#h386434_2
  .jumptemplate target="_self"}]{#p35428581}

The methods of the MFBitmap object provide the following controls and
information:

- [Translate a file in .mfm format, producing a file in .xyz
  format.]{#p35428583}
- [Get the coordinates defining the extent of the .xyz data
  file.]{#p35428584}
- [Translate a file in .xyz format, producing a file in .mfm
  format.]{#p35428585}

## Remarks {#p35428586 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35428587 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFXyz object.

This form is an example interface for the
[ImportMap](importmap_kg_translatorlibs_mfxyzobject_m.htm "ImportMap Method (MFXyz - Keigan Grid)"){#h386434_3
.jumptemplate target="_self"} method of the object:

![](386432.gif){#f386432 .embeddedgiffiletemplate height="284"
width="470" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[ImportMap](importmap_kg_translatorlibs_mfxyzobject_m.htm "ImportMap Method (MFXyz - Keigan Grid)"){#h386434_4
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35428592 .preformatted-small fragmentid="1370946"}
'create the translator object
```

``` {#p35428593 .preformatted-small fragmentid="1373962"}
Dim trXYZ As MFXyz
```

``` {#p35428594 .preformatted-small fragmentid="1373963"}
Set trXYZ = New MFXyz
```

``` {#p35428595 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35428596 .preformatted-small fragmentid="1373964"}
'Set The collision property
```

``` {#p35428597 .preformatted-small fragmentid="1373965"}
If optAdd.value = True Then
```

``` {#p35428598 .preformatted-small fragmentid="1373966"}
    trXYZ.Collision = mfAdd
```

``` {#p35428599 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35428600 .preformatted-small fragmentid="1373967"}
    trXYZ.Collision = mfReplace
```

``` {#p35428601 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35428602 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35428603 .preformatted-small fragmentid="1373968"}
'Set the origin property
```

``` {#p35428604 .preformatted-small fragmentid="1373969"}
If optLower.value = True Then
```

``` {#p35428605 .preformatted-small fragmentid="1373970"}
    trXYZ.Origin = mfLowerLeft
```

``` {#p35428606 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35428607 .preformatted-small fragmentid="1373971"}
    trXYZ.Origin = mfUpperLeft
```

``` {#p35428608 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35428609 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35428610 .preformatted-small fragmentid="1373972"}
'Set the Grid Size porperty
```

``` {#p35428611 .preformatted-small fragmentid="1373973"}
Set trXYZ.GridSize = New MFDistance
```

``` {#p35428612 .preformatted-small fragmentid="1372070"}
If IsNumeric(txtGridSize) Then
```

``` {#p35428613 .preformatted-small fragmentid="1373974"}
    trXYZ.GridSize.Magnitude = CDbl(txtGridSize) 'The magnitude of the grid size
```

``` {#p35428614 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35428615 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35428616 .preformatted-small fragmentid="1372072"}
'Set the units
```

``` {#p35428617 .preformatted-small fragmentid="1372073"}
Select Case cboUnits.ListIndex 
```

``` {#p35428618 .preformatted-small fragmentid="1370956"}
    Case 1
```

``` {#p35428619 .preformatted-small fragmentid="1373975"}
        trXYZ.GridSize.units = mfMillimeters
```

``` {#p35428620 .preformatted-small fragmentid="1372066"}
    Case 2
```

``` {#p35428621 .preformatted-small fragmentid="1373976"}
        trXYZ.GridSize.units = mfCentimeters
```

``` {#p35428622 .preformatted-small fragmentid="1372076"}
    Case 3
```

``` {#p35428623 .preformatted-small fragmentid="1373977"}
        trXYZ.GridSize.units = mfMeters
```

``` {#p35428624 .preformatted-small fragmentid="1372078"}
    Case 4
```

``` {#p35428625 .preformatted-small fragmentid="1373978"}
        trXYZ.GridSize.units = mfKilometers
```

``` {#p35428626 .preformatted-small fragmentid="1367370"}
    Case Else
```

``` {#p35428627 .preformatted-small fragmentid="1373979"}
        trXYZ.GridSize.units = mfNone
```

``` {#p35428628 .preformatted-small fragmentid="478794"}
End Select
```

``` {#p35428629 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35428630 .preformatted-small fragmentid="1372081"}
'Set the east property if the user has not pushed the scan for range button
```

``` {#p35428631 .preformatted-small fragmentid="1373980"}
If IsNull(trXYZ.East) Then
```

``` {#p35428632 .preformatted-small fragmentid="1373981"}
    trXYZ.East = CSng(txtEast)
```

``` {#p35428633 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35428634 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35428635 .preformatted-small fragmentid="1372084"}
'Set the west property if the user has not pushed the scan for range button
```

``` {#p35428636 .preformatted-small fragmentid="1373982"}
If IsNull(trXYZ.West) Then
```

``` {#p35428637 .preformatted-small fragmentid="1373983"}
    trXYZ.West = CSng(txtWest)
```

``` {#p35428638 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35428639 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35428640 .preformatted-small fragmentid="1372087"}
'Set the south property if the user has not pushed the scan for range button
```

``` {#p35428641 .preformatted-small fragmentid="1373984"}
If IsNull(trXYZ.South) Then
```

``` {#p35428642 .preformatted-small fragmentid="1373985"}
    trXYZ.South = CSng(txtSouth)
```

``` {#p35428643 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35428644 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35428645 .preformatted-small fragmentid="1372090"}
'Set the north property if the user has not pushed the scan for range button
```

``` {#p35428646 .preformatted-small fragmentid="1373986"}
If IsNull(trXYZ.North) Then
```

``` {#p35428647 .preformatted-small fragmentid="1373987"}
    trXYZ.North = CSng(txtNorth)
```

``` {#p35428648 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35428649 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35428650 .preformatted-small fragmentid="1370994"}
'run the translator operation
```

``` {#p35428651 .preformatted-small fragmentid="1373988"}
trXYZ.ImportMap
```

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
