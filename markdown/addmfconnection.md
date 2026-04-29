##### AddMFConnection Method (MFDatabase - GeoMedia Grid) {#t380696 .heading5}

The AddMFConnection method creates and returns a new
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"} object.

## Syntax {#p34804805 .heading2 fragmentid="5002"}

`object.AddMFConnection(ConnectionName)`{.monospace}

## Elements {#p34804807 .heading2 fragmentid="321635"}

*object*

Required. The
[MFDatabase](mfdatabase.htm "MFDatabase Object (GeoMedia Grid)"){#h382991
.jumptemplate target="_self"} object

**ConnectionName**

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} supplying the name of the
Connection.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p34804812 .heading2 fragmentid="146480"}

Users are discouraged from using AddMFConnection directly. The
[UpdateConnectionsToGM](updatemfconnectionstogm.htm "UpdateMFConnectionsToGM Method (MFDatabase - GeoMedia Grid)"){#h383094
.jumptemplate target="_self"} method should be used instead.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
