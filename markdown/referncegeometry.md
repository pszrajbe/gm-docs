##### ReferenceGeometry Property (MFWarp - Keigan Grid) {#t382570 .heading5}

The ReferenceGeometry property specifies the
[MFGeometry](mfgeometry.htm "MFGeometry Object (Keigan Grid)"){#h383238
.jumptemplate target="_self"} object that provides the map geometry (the
mathematical model defining the relationship between map coordinates and
real world coordinates) associated with the reference map and used by
the Warp operation. The distribution of input map data values will be
\"warped\" to the reference map geometry and the geometry of the output
map will be the same as that of the reference map.

The coordinate units of the reference map geometry must be the same as
those of the input map geometry, that is, both must be either
Latitude/Longitude or UTM meters.

## Syntax {#p35369349 .heading2 fragmentid="5002"}

`object.ReferenceGeometry`{.monospace}

## Elements {#p35369351 .heading2 fragmentid="321635"}

*object*

Required. The
[MFWarp](mfwarp.htm "MFWarp Object (Keigan Grid)"){#h384939
.jumptemplate target="_self"} object.

## DataType {#p35369354 .heading2 fragmentid="417352"}

[MFGeometry](mfgeometry.htm "MFGeometry Object (Keigan Grid)"){#h383238_2
.jumptemplate target="_self"}

## Remarks {#p35369356 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
