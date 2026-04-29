##### GetUniqueStudyName Method (MFConnection - Grid Analysis) {#t380677 .heading5}

The GetUniqueStudyName method, given a proposed Study Area name, checks
the collection to determine whether the name is in use. If it is being
used, a unique name is created by appending an underscore and the first
(i.e., lowest value) available integer. The resulting character string
is returned.

## Syntax {#p34779989 .heading2 fragmentid="5002"}

`object.GetUniqueStudyName(PreferredName)`{.monospace}

## Elements {#p34779991 .heading2 fragmentid="321635"}

*object*

Required. The
[MFConnection](mfconnection.htm "MFConnection Object (Grid Analysis)"){#h382982
.jumptemplate target="_self"} object

*PreferredName*

Required. The character [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} defining the proposed Study Area
name.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p34779996 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
