##### AddMFStudyArea Method (MFConnection - GeoMedia Grid) {#t380673 .heading5}

The AddMFStudyArea method, when given a Study Area name and a reference
to a GeoMedia CoordSystem object, creates a new Study Area, adding the
MFStudyArea object to the collection.

## Syntax {#p34779998 .heading2 fragmentid="5002"}

`object.AddMFStudyArea(StudyAreaName,NewCoordSystem)`{.monospace}

## Elements {#p34780000 .heading2 fragmentid="321635"}

*object*

Required. The
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"} object

*StudyAreaName*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} defining the Study Area name.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*NewCoordSystem*

Required. A reference to a GeoMedia CoordSystem object.

## Remarks {#p34780007 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
