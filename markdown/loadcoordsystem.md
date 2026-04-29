##### LoadCoordSystem Method (MFStudyArea - GeoMedia Grid) {#t380776 .heading5}

The LoadCoordSystem method, given theCoordGUID of a CoordSystem object
and a connection name, initalizes the internal CoordSystem object. When
the internal CoordSystem object is loaded and intialized successfully,
\"True\" is returned; otherwise, \"False\" is returned.

## Syntax {#p34837162 .heading2 fragmentid="5002"}

`object.LoadCoordSystem(CoordGUID,ConnectionName)`{.monospace}

## Elements {#p34837164 .heading2 fragmentid="321635"}

*object*

Required. The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
.jumptemplate target="_self"} object

*CoordGUID*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} identifying the GeoMedia
CoordSystem Guid.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*ConnectionName*

Required. The character [![](arrowright.gif){#i382963_2 .expandicon
border="0"}String](javascript:toggleBlock('382963_2') "String"){#h382963_2
.expandingblocktemplate target="_self"} giving the connection name.

::: {#d382963_2 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p34837171 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
