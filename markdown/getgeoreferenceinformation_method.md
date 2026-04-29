##### GetGeoReferenceInformation Method (ZIRFLInfo - GeoMedia Grid) {#t380955 .heading5}

The GetGeoReferenceInformation method reads geo-referencing content from
a raster file with the help of an optional external coordinate system
from the ExternalCSFilename property.  Once completed successfully, the
following properties will be populated with information about the file
specified:

- [XCellResolution]{#p34898840}
- [YCellResolution]{#p34898841}
- [CoordSystem]{#p34898842}
- [NorthExtext]{#p34898843}
- [SouthExtent]{#p34898844}
- [EastExtent]{#p34898845}
- [WestExtent]{#p34898846}

The CoordSystem returned will be converted to degrees if the raster
contains unprojected georeferencing information so that the Study Area
will be compatible with GeoMedia Grid.

## Syntax {#p34898848 .heading2 fragmentid="5002"}

`object.GetGeoReferenceInformation`{.monospace}

## Elements {#p34898850 .heading2 fragmentid="321635"}

*object*

Required. The
[ZIRFLInfo](zirflinfo_object.htm "ZIRFLInfo Object (GeoMedia Grid)"){#h383491
.jumptemplate target="_self"} object.

## Return Type {#p34898853 .heading2 fragmentid="267772"}

There is no return type for this method.

## Remarks {#p34898855 .heading2 fragmentid="146480"}

GeoMedia Grid does not currently support non-square cells.
 GetGeoReferenceInformation will throw an exception if the file contains
an X resolution and a Y resolution which are not equal.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
