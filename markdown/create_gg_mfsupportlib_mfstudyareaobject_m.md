##### Create Method (MFStudyArea - GeoMedia Grid) {#t380766 .heading5}

The Create method, although visible, should not be used directly. The
[AddMFStudyArea](addmfstudyarea.htm "AddMFStudyArea Method (MFConnection - GeoMedia Grid)"){#h383044
.jumptemplate target="_self"} method of the
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"} object calls the Create method internally
after creating an
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
.jumptemplate target="_self"} object. The Create method initializes the
object, instantiating all needed objects into memory.

## Syntax {#p34836700 .heading2 fragmentid="5002"}

`object.Create(AreaName,ParentConn,NewCoordSystem)`{.monospace}

## Elements {#p34836702 .heading2 fragmentid="321635"}

*object*

Required. The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951_2
.jumptemplate target="_self"} object

*AreaName*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} naming the new Study Area.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*ParentConn*

Required. The
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982_2
.jumptemplate target="_self"} object defining the connection to the
GeoMedia Warehouse in which the Study Area information is stored.

*NewCoordSystem*

Required. The GeoMedia CoordSystem object that defines the geographic
projection of the Study Area.

## Remarks {#p34836711 .heading2 fragmentid="146480"}

Use the
[AddMFStudyArea](addmfstudyarea.htm "AddMFStudyArea Method (MFConnection - GeoMedia Grid)"){#h383044_2
.jumptemplate target="_self"} method of the
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982_3
.jumptemplate target="_self"} object, rather than the Create method, to
create a new study area.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
