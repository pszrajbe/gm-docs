##### SetGeoReferenceInformation Method (ZIRFLInfo - GeoMedia Grid) {#t380956 .heading5}

The SetGeoReferenceInformation method will write geo-referencing
information to a Tiff file specified in the Filename property.  During
this process a transformation matrix is generated and encoded and a
coordinate system encoded into the file specified by the Filename
property.

## Syntax {#p34898858 .heading2 fragmentid="5002"}

`object.SetGeoReferenceInformation`{.monospace}

## Elements {#p34898860 .heading2 fragmentid="321635"}

*object*

Required. The
[ZIRFLInfo](zirflinfo_object.htm "ZIRFLInfo Object (GeoMedia Grid)"){#h383491
.jumptemplate target="_self"} object.

## Return Type {#p34898863 .heading2 fragmentid="267772"}

There is no return type for this method.

## Remarks {#p34898865 .heading2 fragmentid="146480"}

The SetGeoReferenceInformation method requires that the following
properties be populated:

- [CoordSystem]{#p34898867}
- [Filename]{#p34898868}
- [WestExtent]{#p34898869}
- [NorthExtent]{#p34898870}
- [XCellResolution]{#p34898871}
- [YCellResolution]{#p34898872}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
