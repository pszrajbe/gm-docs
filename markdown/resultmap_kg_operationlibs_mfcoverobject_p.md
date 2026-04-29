##### ResultMap Property (MFCover - Keigan Grid) {#t381987 .heading5}

The ResultMap property defines the output map. The output map has all
the non Void values of the map \"on top\" of the stack, and cells that
have value Void in the top map take on the first encountered non
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} value of the maps beneath.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

Depending on the value of the
[Mosaic](mosaic.htm "Mosaic Property (MFCover - Keigan Grid)"){#h385085
.jumptemplate target="_self"} property, the output map dimensions are
either equivalent to the intersection of the input maps, or encompass
the union of the input maps.

## Syntax {#p35521013 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35521015 .heading2 fragmentid="321635"}

*object*

Required. The
[MFCover](mfcover.htm "MFCover Object (Keigan Grid)"){#h384911
.jumptemplate target="_self"} object.

## DataType {#p35521018 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35521020 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
