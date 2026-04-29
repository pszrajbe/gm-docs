##### ParseRangeList Method (MFRangeList - Keigan Grid) {#t381475 .heading5}

The ParseRangeList method builds the range list using the specified
character string as input. A value range is indicated by the starting
and ending values, separated by three period characters. Value ranges
are separated by commas.

For example, the value range from 2 to 19, inclusive, would be
represented: 2\...19. An example of a list of three value ranges:
8\...23, 27\...39, 40\...301.

If this method is invoked when a range list already exists, the existing
range list is released and replaced by the list built with this method.

## Syntax {#p35221434 .heading2 fragmentid="5002"}

`object.ParseRangeList(Val)`{.monospace}

## Elements {#p35221436 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRangeList](mfrangelist.htm "MFRangeList Object (Keigan Grid)"){#h383706
.jumptemplate target="_self"} object.

*Val*

Required. The [![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} describing the value ranges of
the collection.

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p35221442 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
