##### TSCoordSysMatches Method (MFStudyArea - Grid Analysis) {#t380783 .heading5}

The TSCoordSysMatches method compares the GeoMedia geographic projection
and coordinate system information referenced by the CoordGuid parameter
with that of the current Study Area. If the two sets of
geographic/coordinate information match, \"True\" is returned.

## Syntax {#p34850749 .heading2 fragmentid="5002"}

`object.TSCoordSysMatches(CoordGuid)`{.monospace}

## Elements {#p34850751 .heading2 fragmentid="321635"}

*object*

Required. The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object

*CoordGuid*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} identifying the GeoMedia
CoordGUID.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p34850756 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
