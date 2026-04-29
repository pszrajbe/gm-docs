##### GetRangeListString Method (MFRangeList - Keigan Grid) {#t381473 .heading5}

The GetRangeListString method returns a character
[![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} describing the value ranges of
the collection. A value range is indicated by the starting and ending
values, separated by three period characters. Value ranges are separated
by commas.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

For example, the value range from 8 to 23, inclusive, would be
represented: 8\...23. An example of a list of three value ranges:
8\...23, 24\...56, 59\...131.

## Syntax {#p35221414 .heading2 fragmentid="5002"}

`object.GetRangeListString`{.monospace}

## Elements {#p35221416 .heading2 fragmentid="321635"}

**object**

Required. The
[MFRangeList](mfrangelist.htm "MFRangeList Object (Keigan Grid)"){#h383706
.jumptemplate target="_self"} object.

## Remarks {#p35221420 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
