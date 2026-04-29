##### SingleTiePoint Property (MFTiff - Keigan Grid) {#t382885 .heading5}

The SingleTiePoint property is used in conjunction with the
CoordinateSystem property. When the SingleTiePoint property is \"True,\"
the coordinate information exported to the GeoTIFF file is a single tie
point from the map geometry named by the CoordinateSystem property. Some
GIS software packages recognize only one tie point when reading files in
GeoTIFF format.

## Syntax {#p35428376 .heading2 fragmentid="5002"}

`object.SingleTiePoint`{.monospace}

## Elements {#p35428378 .heading2 fragmentid="321635"}

*object*

Required. The
[MFTiff](mftiff.htm "MFTiff Object (Keigan Grid)"){#h385996
.jumptemplate target="_self"} object.

## DataType {#p35428381 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35428383 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
