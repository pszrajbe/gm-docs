### MFTiff Object (Keigan Grid) {#t382871 .heading3}

The MFTiff object is used to import and export files in Tagged Image
File Format. TIFF is a standard raster graphic format for Windows,
Macintosh, and UNIX platforms. GeoTIFF is a TIFF-based interchange
format for georeferenced raster imagery. GeoTIFF files are used for
remote sensing, GIS, cartographic, and surveying images. When a GeoTiff
file is imported, the associated map geometry is also imported and
stored as part of the result map.

The MFTiff object can be used to translate grayscale images (1, 2, 4, or
8 bits deep), paletted color images (1, 2, 4, or 8 bits deep), or full
color images (24 bits deep).

To translate a file from .tif to .mfm format using the
[ImportMap](importmap_kg_translatorlibs_mftiffobject_m.htm "ImportMap Method (MFTiff - Keigan Grid)"){#h386409
.jumptemplate target="_self"} method, the
[FileName](filename_kg_translatorlibs_mftiffobject_p.htm "FileName Property (MFTiff - Keigan Grid)"){#h386410
.jumptemplate target="_self"} property must be defined.

To translate a file from .mfm to .tif format using the
[ExportMap](exportmap_kg_translatorlibs_mftiffobject_m.htm "ExportMap Method (MFTiff - Keigan Grid)"){#h386411
.jumptemplate target="_self"} method, the
[ByteOrder](byteorder_kg_translatorlibs_mftiffobject_p.htm "ByteOrder Property (MFTiff - Keigan Grid)"){#h386412
.jumptemplate target="_self"},
[Depth](depth_kg_translatorlibs_mftiffobject_p.htm "Depth Property (MFTiff - Keigan Grid)"){#h386413
.jumptemplate target="_self"}, and
[SourceMap](sourcemap_kg_translatorlibs_mftiffobject_p.htm "SourceMap Property (MFTiff - Keigan Grid)"){#h386414
.jumptemplate target="_self"} properties must be defined. The
[CoordinateSystem](coordinatesystem_kg_translatorlibs_mftiffobject_p.htm "CoordinateSystem Property (MFTiff - Keigan Grid)"){#h386415
.jumptemplate target="_self"} and
[SingleTiePoint](singletiepoint.htm "SingleTiePoint Property (MFTiff - Keigan Grid)"){#h386416
.jumptemplate target="_self"} properties are optional.

## Properties {#p35427860 .heading2 fragmentid="900"}

- [[ByteOrder](byteorder_kg_translatorlibs_mftiffobject_p.htm "ByteOrder Property (MFTiff - Keigan Grid)"){#h386412_2
  .jumptemplate target="_self"}]{#p35427861}
- [[CoordinateSystem](coordinatesystem_kg_translatorlibs_mftiffobject_p.htm "CoordinateSystem Property (MFTiff - Keigan Grid)"){#h386415_2
  .jumptemplate target="_self"}]{#p35427862}
- [[Depth](depth_kg_translatorlibs_mftiffobject_p.htm "Depth Property (MFTiff - Keigan Grid)"){#h386413_2
  .jumptemplate target="_self"}]{#p35427863}
- [[FileName](filename_kg_translatorlibs_mftiffobject_p.htm "FileName Property (MFTiff - Keigan Grid)"){#h386410_2
  .jumptemplate target="_self"}]{#p35427864}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mftiffobject_p.htm "ProgressIndicator Property (MFTiff - Keigan Grid)"){#h386417
  .jumptemplate target="_self"}]{#p35427865}
- [[ResultMap](resultmap_kg_translatorlibs_mftiffobject_p.htm "ResultMap Property (MFTiff - Keigan Grid)"){#h386418
  .jumptemplate target="_self"}]{#p35427866}
- [[SingleTiePoint](singletiepoint.htm "SingleTiePoint Property (MFTiff - Keigan Grid)"){#h386416_2
  .jumptemplate target="_self"}]{#p35427867}
- [[SourceMap](sourcemap_kg_translatorlibs_mftiffobject_p.htm "SourceMap Property (MFTiff - Keigan Grid)"){#h386414_2
  .jumptemplate target="_self"}]{#p35427868}

The properties of the MFTif object provide the following information and
controls:

- [Specify the byte order of data in the TIFF file.]{#p35427870}
- [Specify the map geometry associated with the .mfm file used to define
  the coordinate system of the resulting TIFF file.]{#p35427871}
- [Specify the color depth of the exported TIFF file.]{#p35427872}
- [Give the file name of the file to be imported, or the file resulting
  from exporting a .mfm file.]{#p35427873}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35427874}
- [Define the output map.]{#p35427875}
- [Specify whether an entire map geometry or only a single tie point be
  used to define the coordinate system of the exported TIFF
  file.]{#p35427876}
- [Specify the input map.]{#p35427877}

## Methods {#p35427878 .heading2 fragmentid="58763"}

- [[ExportMap](exportmap_kg_translatorlibs_mftiffobject_m.htm "ExportMap Method (MFTiff - Keigan Grid)"){#h386411_2
  .jumptemplate target="_self"}]{#p35427879}
- [[ImportMap](importmap_kg_translatorlibs_mftiffobject_m.htm "ImportMap Method (MFTiff - Keigan Grid)"){#h386409_2
  .jumptemplate target="_self"}]{#p35427880}

The methods of the MFTif object provide the following controls and
information:

- [Translate a file in .mfm format, producing a file in .tif
  format.]{#p35427882}
- [Translate a file in .tif format, producing a file in .mfm
  format.]{#p35427883}

## Remarks {#p35427884 .heading2 fragmentid="146480"}

## Sample Form Layout and Code {#p35427885 .heading2 fragmentid="1347791"}

The sample form here, and the code section below, are based on the
sample \"MFcontainer\" project. The MFcontainer project is provided in
the distribution package of Keigan Grid and it demonstrates some of the
capabilities of Keigan Grid. Refer to the MFcontainer project for a
comprehensive example implementation of the MFTiff object.

This form is an example interface for the
[ExportMap](exportmap_kg_translatorlibs_mftiffobject_m.htm "ExportMap Method (MFTiff - Keigan Grid)"){#h386411_3
.jumptemplate target="_self"} method of the object:

![](386407.gif){#f386407 .embeddedgiffiletemplate height="272"
width="382" vspace="0" hspace="0" align="bottom" border="0"}

This code section illustrates setting up for the
[ExportMap](exportmap_kg_translatorlibs_mftiffobject_m.htm "ExportMap Method (MFTiff - Keigan Grid)"){#h386411_4
.jumptemplate target="_self"} method of the object. The code makes
reference to elements in the sample form found above.

``` {#p35427890 .preformatted-small fragmentid="1366749"}
'm_MapLayers is a MFRasterLayers object holding a collection of map layers
```

``` {#p35427891 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35427892 .preformatted-small fragmentid="1370946"}
'create the translator object
```

``` {#p35427893 .preformatted-small fragmentid="1373923"}
Dim trTIFFExport As MFTiff
```

``` {#p35427894 .preformatted-small fragmentid="1373924"}
Set trTIFFExport = New MFTiff
```

``` {#p35427895 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35427896 .preformatted-small fragmentid="1373925"}
'Export the active map layer
```

``` {#p35427897 .preformatted-small fragmentid="1373926"}
Set trTIFFExport.SourceMap = m_MapLayers.Active.Map
```

``` {#p35427898 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35427899 .preformatted-small fragmentid="1373927"}
'set The name of the file to be translated
```

``` {#p35427900 .preformatted-small fragmentid="1373928"}
trTIFFExport.FileName = sFileName
```

``` {#p35427901 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35427902 .preformatted-small fragmentid="1373929"}
'Set the depth property
```

``` {#p35427903 .preformatted-small fragmentid="1373930"}
If optOne.value = True Then
```

``` {#p35427904 .preformatted-small fragmentid="1373931"}
    trTIFFExport.Depth = mfZoneColors24Bits
```

``` {#p35427905 .preformatted-small fragmentid="1373932"}
ElseIf optTwo.value = True Then
```

``` {#p35427906 .preformatted-small fragmentid="1373933"}
    trTIFFExport.Depth = mfZoneColors8BitsPalette
```

``` {#p35427907 .preformatted-small fragmentid="1373934"}
ElseIf optThree.value = True Then
```

``` {#p35427908 .preformatted-small fragmentid="1373935"}
    trTIFFExport.Depth = mfZoneValues16BitsColors
```

``` {#p35427909 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35427910 .preformatted-small fragmentid="1373936"}
    trTIFFExport.Depth = mfZoneValues8BitsGrayscale
```

``` {#p35427911 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35427912 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35427913 .preformatted-small fragmentid="1373937"}
'Set the Byte order property
```

``` {#p35427914 .preformatted-small fragmentid="1373938"}
If chkMac.value = 1 Then
```

``` {#p35427915 .preformatted-small fragmentid="1373939"}
    trTIFFExport.ByteOrder = mfBigEndian
```

``` {#p35427916 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35427917 .preformatted-small fragmentid="1373940"}
    trTIFFExport.ByteOrder = mfLittleEndian
```

``` {#p35427918 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35427919 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35427920 .preformatted-small fragmentid="1373941"}
'Set the single tie point
```

``` {#p35427921 .preformatted-small fragmentid="1373942"}
If chkSingle.value = 1 Then
```

``` {#p35427922 .preformatted-small fragmentid="1373943"}
    trTIFFExport.SingleTiePoint = True
```

``` {#p35427923 .preformatted-small fragmentid="245057"}
Else
```

``` {#p35427924 .preformatted-small fragmentid="1373944"}
    trTIFFExport.SingleTiePoint = False
```

``` {#p35427925 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35427926 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35427927 .preformatted-small fragmentid="1373945"}
'Set the Coordinate system property
```

``` {#p35427928 .preformatted-small fragmentid="1373946"}
If Not cboCoordinate.ListIndex = 0 Then
```

``` {#p35427929 .preformatted-small fragmentid="1373947"}
    Set trTIFFExport.CoordinateSystem = m_MapLayers.Active.Map.Geometries.Item(cboCoordinate.ListIndex)
```

``` {#p35427930 .preformatted-small fragmentid="438328"}
End If
```

``` {#p35427931 .preformatted-small fragmentid="1366511"}
''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
```

``` {#p35427932 .preformatted-small fragmentid="1370994"}
'run the translator operation
```

``` {#p35427933 .preformatted-small fragmentid="1373948"}
trTIFFExport.ExportMap
```

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
