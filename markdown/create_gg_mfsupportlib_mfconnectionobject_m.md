##### Create Method (MFConnection - GeoMedia Grid) {#t380674 .heading5}

The Create method initializes a new
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"} object. *Do not use this method directly.*

## Syntax {#p34779941 .heading2 fragmentid="5002"}

`object.Create(ConnName,Conn,Parent)`{.monospace}

## Elements {#p34779943 .heading2 fragmentid="321635"}

*object*

Required. The
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982_2
.jumptemplate target="_self"} object

*ConnName*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} naming the Connection.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*Conn*

Required. The GeoMedia Connection object.

*Parent*

Required. The
[MFDatabase](mfdatabase.htm "MFDatabase Object (GeoMedia Grid)"){#h382991
.jumptemplate target="_self"} object to which the connection belongs.

## Remarks {#p34779952 .heading2 fragmentid="146480"}

Create is used by
[MFDatabase](mfdatabase.htm "MFDatabase Object (GeoMedia Grid)"){#h382991_2
.jumptemplate target="_self"}
[AddMFConnection](addmfconnection.htm "AddMFConnection Method (MFDatabase - GeoMedia Grid)"){#h383058
.jumptemplate target="_self"}, and should not be called directly.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
