##### SouthExtent Property (MFArcInfoAscii - Keigan Grid) {#t382613 .heading5}

TheSouthExtent property specifies the southern extent of the map data to
be imported to .mfm format. This value must reflect the coordinate
system of the input file and must be within the range of
North-South(Y-coordinate) values present in the input map. The
SouthExtent property in conjunction with the EastExtent, WestExtent, and
NorthExtent properties can be used to specify the entire map or a
subscene of the map for import.

## Syntax {#p35370458 .heading2 fragmentid="5002"}

`object.SouthExtent`{.monospace}

## Elements {#p35370460 .heading2 fragmentid="321635"}

*object*

Required. The
[MFArcInfoAscii](mfarcinfoascii.htm "MFArcInfoAscii Object (Keigan Grid)"){#h386015
.jumptemplate target="_self"} object.

## DataType {#p35370463 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}*.*

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35370465 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
