### MFArcInfoAscii Object (Keigan Grid) {#t382595 .heading3}

The MFArcInfoAscii object is used to import and export raster map data
in ArcINFO ASCII raster format. An ArcINFO ASCII file consists of an
ASCII text file containing a TAB-delimited grid of cell values, and
having the file extension \".asc.\" A CSF (Coordinate System File having
extension \".csf\") of coordinate system (either geographic or
projection) information for the data must also be available. Data values
can be either fixed point/integer or floating point/real.

The header section of the file contains placement and reference
information, and is followed by the TAB-delimited data values. An
example of a header section, and the first seven data values, looks like
this:

``` {#p35435283 .preformatted-small fragmentid="1343585"}
ncols 262
nrows 227
xllcorner 383927
yllcorner 380863
cellsize 63.756
NODATA_value -9999
-9999 -9999 34 56 98 0 -9999 etc...
```

## Properties {#p35435284 .heading2 fragmentid="900"}

- [[CellResolution](cellresolution_kg_translatorlibs_mfarcinfoasciiobject_p.htm "CellResolution Property (MFArcInfoAscii - Keigan Grid)"){#h385999
  .jumptemplate target="_self"}]{#p35435285}
- [[EastExtent](eastextent.htm "EastExtent Property (MFArcInfoAscii - Keigan Grid)"){#h386000
  .jumptemplate target="_self"}]{#p35435286}
- [[FileName](getcoordinfo_gg_translatorlibs_mfarcinfoasciiinfoobject_m.htm "GetCoordInfo Method (MFArcInfoASCIIInfo - GeoMedia Grid)"){#h383302
  .jumptemplate target="_self"}]{#p35435287}
- [[GeometryName](gridsize_kg_translatorlibs_mfarcinfoobject_p.htm "GridSize Property (MFArcInfo - Keigan Grid)"){#h386001
  .jumptemplate target="_self"}]{#p35435288}
- [[MapType](maptype_kg_translatorlibs_mfarcinfoasciiobject_p.htm "MapType Property (MFArcInfoAscii - Keigan Grid)"){#h386002
  .jumptemplate target="_self"}]{#p35435289}
- [[NoDataValue](nodatavalue.htm "NoDataValue Property (MFArcInfoAscii - Keigan Grid)"){#h386003
  .jumptemplate target="_self"}]{#p35435290}
- [[NorthExtent](northextent.htm "NorthExtent Property (MFArcInfoAscii - Keigan Grid)"){#h386004
  .jumptemplate target="_self"}]{#p35435291}
- [[NumberOfColumns](numberofcolumns.htm "NumberOfColumns Property (MFArcInfoAscii - Keigan Grid)"){#h386005
  .jumptemplate target="_self"}]{#p35435292}
- [[NumberOfRows](numberofrows.htm "NumberOfRows Property (MFArcInfoAscii - Keigan Grid)"){#h386006
  .jumptemplate target="_self"}]{#p35435293}
- [[ProgressIndicator](progressindicator_kg_translatorlibs_mfarcinfoasciiobject_p.htm "ProgressIndicator Property (MFArcInfoAscii - Keigan Grid)"){#h386007
  .jumptemplate target="_self"}]{#p35435294}
- [[ResultMap](resultmap_kg_translatorlibs_mfarcinfoobject_p.htm "ResultMap Property (MFArcInfo - Keigan Grid)"){#h386008
  .jumptemplate target="_self"}]{#p35435295}
- [[SourceMap](sourcemap_kg_translatorlibs_mfarcinfoasciiobject_p.htm "SourceMap Property (MFArcInfoAscii - Keigan Grid)"){#h386009
  .jumptemplate target="_self"}]{#p35435296}
- [[SouthExtent](southextent.htm "SouthExtent Property (MFArcInfoAscii - Keigan Grid)"){#h386010
  .jumptemplate target="_self"}]{#p35435297}
- [[WestExtent](westextent.htm "WestExtent Property (MFArcInfoAscii - Keigan Grid)"){#h386011
  .jumptemplate target="_self"}]{#p35435298}

The properties of the MFArcInfoAscii object provide the following
information and controls:

- [Specify the units and magnitude of cell resolution.]{#p35435300}
- [Specify the easternmost coordinate of the file to be
  imported.]{#p35435301}
- [Give the file name of the file to be imported.]{#p35435302}
- [x]{#p35435303}
- [Specify whether map data values are fixed point or floating point
  values.]{#p35435304}
- [Specify a value indicating \"no data\" as a cell data
  value.]{#p35435305}
- [Specify the grid interval of the resulting raster map.]{#p35435306}
- [Specify the northernmost coordinate of the file to be
  imported.]{#p35435307}
- [Give the number of columns in the raster map.]{#p35435308}
- [Give the number of rows in the raster map.]{#p35435309}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35435310}
- [Define the output map.]{#p35435311}
- [Define the input .mfm map to be exported to ArcINFO ASCII
  format.]{#p35435312}
- [Specify the southernmost coordinate of the file to be
  imported.]{#p35435313}
- [Specify the westernmost coordinate of the file to be
  imported.]{#p35435314}

## Methods {#p35435315 .heading2 fragmentid="58763"}

- [ExportMap]{#p35435316}
- [[GetCoordinatesRange](getcoordinatesrange_kg_translatorlibs_mfarcinfoobject_m.htm "GetCoordinatesRange Method (MFArcInfo - Keigan Grid)"){#h386012
  .jumptemplate target="_self"}]{#p35435317}
- [[ImportMap](importmap_kg_translatorlibs_mfarcinfoobject_m.htm "ImportMap Method (MFArcInfo - Keigan Grid)"){#h386013
  .jumptemplate target="_self"}]{#p35435318}

The methods of the MFArcInfoAscii object provide the following controls
and information:

- [Translate a file in .mfm format, producing a file in ArcINFO ASCII
  (.asc) format.]{#p35435320}
- [Return the coordinates defining the extents of the input
  map.]{#p35435321}
- [Translate a file in ArcINFO ASCII (.asc) format, producing a file in
  .mfm format.]{#p35435322}

## Remarks {#p35435323 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
