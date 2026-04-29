#### MFTiffInfo Object (GeoMedia Grid) {#t380926 .heading4}

The MFTiffInfo object returns information about raster data in TIFF
format. There are two georeferencing options available with TIFF files:
GeoTIFF format with an internal coordinate system and tie-points; or,
TIFF world file (.tfw extension) with Coordinate System File (.csf
extension). The body of the file is not read.

Tagged Image File Format (TIFF) is a standard raster graphic format for
Windows, Macintosh, and UNIX platforms.

When the
[GetCoordInfo](getcoordinfo_gg_translatorlibs_mftiffinfolib_mftiffinfoobject_m.htm "GetCoordInfo Method (MFTiffInfo - GeoMedia Grid)"){#h383443
.jumptemplate target="_self"} method is invoked, a dialog box appears:

![](383439.gif){#f383439 .embeddedgiffiletemplate height="284"
width="497" vspace="0" hspace="0" align="bottom" border="0"}

Raster data files in GeoTIFF format have georeferencing data imbedded in
the file. When the GeoTIFF radio button is selected, the Georeference
details fields are blanked out. However, the user must still supply the
cell resolution units.

![](383440.gif){#f383440 .embeddedgiffiletemplate height="284"
width="497" vspace="0" hspace="0" align="bottom" border="0"}

TIFF files without internal georeferencing data must be accompanied by
both a Coordinate System File (.csf) and a World File (.tfw). The names
and file paths for these files must be entered, as well as the units of
cell resolution.

![](383441.gif){#f383441 .embeddedgiffiletemplate height="284"
width="497" vspace="0" hspace="0" align="bottom" border="0"}

For information about Coordinate System Files, including their format
and creation, see GeoMedia documentation.

## Properties {#p34893055 .heading2 fragmentid="900"}

- [[CellRes](cellres_gg_translatorlibs_mftiffinfolib_mftiffinfoobject_p.htm "CellRes Property (MFTiffInfo - GeoMedia Grid)"){#h383444
  .jumptemplate target="_self"}]{#p34893056}
- [[CoordSystem](coordsystem_gg_translatorlibs_mftiffinfolib_mftiffinfoobject_p.htm "CoordSystem Property (MFTiffInfo - GeoMedia Grid)"){#h383445
  .jumptemplate target="_self"}]{#p34893057}
- [[Extent](extent_gg_translatorlibs_mftiffinfolib_mftiffinfoobject_p.htm "Extent Property (MFTiffInfo - GeoMedia Grid)"){#h383446
  .jumptemplate target="_self"}]{#p34893058}
- [[FileName](filename_gg_translatorlibs_mftiffinfolib_mftiffinfoobject_p.htm "FileName Property (MFTiffInfo - GeoMedia Grid)"){#h383447
  .jumptemplate target="_self"}]{#p34893059}
- [[Map](map_gg_translatorlibs_mftiffinfolib_mftiffinfoobject_p.htm "Map Property (MFTiffInfo - GeoMedia Grid)"){#h383448
  .jumptemplate target="_self"}]{#p34893060}
- [[ProgressIndicator](progressindicator_gg_translatorlibs_mftiffinfolib_mftiffinfoobject_p.htm "ProgressIndicator Property (MFTiffInfo - GeoMedia Grid)"){#h383449
  .jumptemplate target="_self"}]{#p34893061}
- [[Title](title_gg_translatorlibs_mfdeminfoobject_p.htm "Title Property (MFDemInfo - GeoMedia Grid)"){#h383323
  .jumptemplate target="_self"}]{#p34893062}

The properties of the MFTiffInfo object provide the following
information:

- [The cell resolution.]{#p34893064}
- [The geographic coordinate system.]{#p34893065}
- [A specified extent (North, East, etc.).]{#p34893066}
- [The name of theTIFF file]{#p34893067}
- [x]{#p34893068}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p34893069}
- [The title of the file.]{#p34893070}

## Methods {#p34893071 .heading2 fragmentid="58763"}

- [[GetCoordInfo](getcoordinfo_gg_translatorlibs_mftiffinfolib_mftiffinfoobject_m.htm "GetCoordInfo Method (MFTiffInfo - GeoMedia Grid)"){#h383443_2
  .jumptemplate target="_self"}]{#p34893072}

The method of the MFTiffInfo object:

- [Return the geographic coordinate information of the
  file.]{#p34893074}

## Remarks {#p34893075 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
