##### CommentStart Method (MFMap - Keigan Grid) {#t381387 .heading5}

The CommentStart method starts recording information on map history that
will be stored as text in a Comment. Map history information includes
time and date information, the name and version of operation(s) and/or
translators used to create it.

## Syntax {#p35218009 .heading2 fragmentid="5002"}

`object.CommentStart(OperationName,OperationVersion)`{.monospace}

## Elements {#p35218011 .heading2 fragmentid="321635"}

*object*

Required. The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"} object.

*OperationName*

Required. [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"}.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

*OperationVersion*

Required. String.

## Remarks {#p35218018 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
