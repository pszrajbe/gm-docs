### MFArcInfoASCIIInfo Object (GeoMedia Grid) {#t380819 .heading3}

The MFArcInfoASCIIInfo object returns information from the header of an
ArcInfo ASCII-formatted file, and from user input. The body of the file
is not read.

A file in ArcINFO ASCII raster format consists of an ASCII text file
containing a TAB-delimited grid of cell values, and having the file
extension \".asc.\"

The header section of the file contains placement and reference
information, and is followed by the TAB-delimited data values. An
example of a header section, and the first seven data values, looks like
this:

`ncols 262`{.monospace}

`nrows 227`{.monospace}

`xllcorner 383927`{.monospace}

`yllcorner 380863`{.monospace}

`cellsize 63.756`{.monospace}

`NODATA_value -9999`{.monospace}

`-9999 -9999 34 56 98 0 -9999 `{.monospace}etc\...

When the
[GetCoordInfo](getcoordinfo_gg_translatorlibs_mfarcinfoasciiinfoobject_m.htm "GetCoordInfo Method (MFArcInfoASCIIInfo - GeoMedia Grid)"){#h383302
.jumptemplate target="_self"} method is invoked, a dialog box appears:

![](383300.gif){#f383300 .embeddedgiffiletemplate height="224"
width="514" vspace="0" hspace="0" align="bottom" border="0"}

The south and west extents, and the magnitude of the cell resolution are
supplied by the file header. The user must enter the units of the cell
resolution and the file name and path for the Coordinate System File
(.csf) that supplies coordinate system information for the ArcINFO ASCII
file.

For more information on Coordinate System Files, see the GeoMedia User
documentation.

## Properties {#p34861025 .heading2 fragmentid="900"}

- [[CellRes](cellres_gg_translatorlibs_mfarcinfoasciiinfoobject_p.htm "CellRes Property (MFArcInfoASCIIInfo - GeoMedia Grid)"){#h383303
  .jumptemplate target="_self"}]{#p34861026}
- [[CoordSystem](coordsystem_gg_translatorlibs_mfarcinfoasciiinfoobject_p.htm "CoordSystem Property (MFArcInfoASCIIInfo - GeoMedia Grid)"){#h383304
  .jumptemplate target="_self"}]{#p34861027}
- [[Extent](extent_gg_translatorlibs_mfarcinfoasciiinfoobject_p.htm "Extent Property (MFArcInfoASCIIInfo - GeoMedia Grid)"){#h383305
  .jumptemplate target="_self"}]{#p34861028}
- [[FileName](filename_kg_translatorlibs_mfarcinfoasciiobject_p.htm "FileName Property (MFArcInfoAscii - Keigan Grid)"){#h383306
  .jumptemplate target="_self"}]{#p34861029}
- [[Title](title_gg_translatorlibs_mfarcinfoasciiinfoobject_p.htm "Title Property (MFArcInfoASCIIInfo - GeoMedia Grid)"){#h383307
  .jumptemplate target="_self"}]{#p34861030}

The properties of the MFArcInfoASCIIInfo object provide the following
information:

- [The cell resolution.]{#p34861032}
- [The geographic coordinate system.]{#p34861033}
- [A specified extent (North, East, etc.).]{#p34861034}
- [The name of the file.]{#p34861035}
- [The title of the file.]{#p34861036}

## Methods {#p34861037 .heading2 fragmentid="58763"}

- [[GetCoordInfo](getcoordinfo_gg_translatorlibs_mfarcinfoasciiinfoobject_m.htm "GetCoordInfo Method (MFArcInfoASCIIInfo - GeoMedia Grid)"){#h383302_2
  .jumptemplate target="_self"}]{#p34861038}

The methods of the MFArcInfoASCIIInfo object

- [Return the geographic coordinate information of the
  file.]{#p34861040}

## Remarks {#p34861041 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
