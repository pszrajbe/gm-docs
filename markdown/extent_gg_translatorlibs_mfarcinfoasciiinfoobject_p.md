##### Extent Property (MFArcInfoASCIIInfo - GeoMedia Grid) {#t380827 .heading5}

The extents of a map are the coordinates of the minimum bounding
rectangle, i.e., xmin,ymin and xmax,ymax. The Extent property returns
the coordinate value, in the coordinate system associated with the map,
of the specified direction. For example, if \"North\" is specified, the
value for the northern extent will be returned; if West is specified ,
the value for the western extent will be returned.

## Syntax {#p34862611 .heading2 fragmentid="5002"}

`object.Extent(Direction)`{.monospace}

## Elements {#p34862613 .heading2 fragmentid="321635"}

*object*

Required. The
[MFArcInfoASCIIInfo](mfarcinfoasciiinfo.htm "MFArcInfoASCIIInfo Object (GeoMedia Grid)"){#h383286
.jumptemplate target="_self"} object.

*Direction*

Required. Of type
[ExtentDirection](extentdirection_gg_translatorlibs_mfdeminfoobject_en.htm "ExtentDirection Enumeration (GeoMedia Grid)"){#h383314
.jumptemplate target="_self"}, indicates which extent (north, east,
south, west) will be returned.

## DataType {#p34862618 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}, read-only.

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p34862620 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
