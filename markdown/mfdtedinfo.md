### MFDtedInfo Object (GeoMedia Grid)Object {#t380845 .heading3}

The MFDemInfo object returns information from the header of an
DTED-formatted file, without reading the body of the file.

A DTED (Digital Terrain Elevation Data)file is a data file of terrain
heights, in a format specified and used by the US Department of Defense.
DTED Level 0, 1, and 2 files are designated by file extensions .dt0,
dt1, and dt2. These files represent 1-degree by 1-degree extents,
defined by whole degree latitude and longitude lines, with terrain
elevation information expressed in meters.

## Properties {#p34866532 .heading2 fragmentid="900"}

- [[CellRes](title_gg_translatorlibs_mfdeminfoobject_p.htm "Title Property (MFDemInfo - GeoMedia Grid)"){#h383323
  .jumptemplate target="_self"}]{#p34866533}
- [[CoordSystem](coordsystem_gg_translatorlibs_mfdeminfoobject_p.htm "CoordSystem Property (MFDemInfo - GeoMedia Grid)"){#h383319
  .jumptemplate target="_self"}]{#p34866534}
- [[ElevationUnits](elevationunits_gg_translatorlibs_mfdeminfoobject_p.htm "ElevationUnits Property (MFDemInfo - GeoMedia Grid)"){#h383320
  .jumptemplate target="_self"}]{#p34866535}
- [[Extent](extent_gg_translatorlibs_mfdeminfoobject_p.htm "Extent Property (MFDemInfo - GeoMedia Grid)"){#h383309
  .jumptemplate target="_self"}]{#p34866536}
- [[Extents](extents_gg_translatorlibs_mfdeminfoobject_p.htm "Extents Property (MFDemInfo - GeoMedia Grid)"){#h383321
  .jumptemplate target="_self"}]{#p34866537}
- [[FileName](filename_kg_translatorlibs_mfdemobject_p.htm "FileName Property (MFDem - Keigan Grid)"){#h383335
  .jumptemplate target="_self"}]{#p34866538}
- [[Title](title_gg_translatorlibs_mfdeminfoobject_p.htm "Title Property (MFDemInfo - GeoMedia Grid)"){#h383323_2
  .jumptemplate target="_self"}]{#p34866539}

The properties of the MFDemInfo object provide the following
information:

- [The cell resolution.]{#p34866541}
- [The geographic coordinate system.]{#p34866542}
- [The elevation units.]{#p34866543}
- [A specified extent (North, East, etc.) or all four
  extents.]{#p34866544}
- [The name of the file]{#p34866545}
- [The title of the file.]{#p34866546}

## Methods {#p34866547 .heading2 fragmentid="58763"}

- [[GetCoordInfo](getcoordinfo_gg_translatorlibs_mfdeminfoobject_m.htm "GetCoordInfo Method (MFDemInfo - GeoMedia Grid)"){#h383324
  .jumptemplate target="_self"}]{#p34866548}

The method of the MFDemInfo object returns the geographic coordinate
information of the file.

## Remarks {#p34866550 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
