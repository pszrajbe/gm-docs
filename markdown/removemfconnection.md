##### RemoveMFConnection Method (MFDatabase - Grid Analysis) {#t380702 .heading5}

The RemoveMFConnection method, when given a string defining the name of
an
[MFConnection](mfconnection.htm "MFConnection Object (Grid Analysis)"){#h382982
.jumptemplate target="_self"} object, removes that object from the
collection.

## Syntax {#p34805299 .heading2 fragmentid="5002"}

`object.RemoveMFConnection(ConnectionName)`{.monospace}

## Elements {#p34805301 .heading2 fragmentid="321635"}

*object*

Required. The
[MFDatabase](mfdatabase.htm "MFDatabase Object (Grid Analysis)"){#h382991
.jumptemplate target="_self"} object

*ConnectionName*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} array.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p34805306 .heading2 fragmentid="146480"}

A\"True\" is returned when the removal is successful, and a\"False\" is
returned when the removal is not successful.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
