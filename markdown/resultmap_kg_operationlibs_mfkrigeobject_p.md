##### ResultMap Property (MFKrige - Keigan Grid) {#t382252 .heading5}

The ResultMap property defines the output map in which cells
corresponding to cells having value [![](arrowright.gif){#i388396
.expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} in the input map are assigned
new, interpolated values obtained using the krige interpolation method.
All cells having non-Void values in the input map retain those value in
the results map.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35522483 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35522485 .heading2 fragmentid="321635"}

*object*

Required. The
[MFKrige](mfkrige.htm "MFKrige Object (Keigan Grid)"){#h384929
.jumptemplate target="_self"} object.

## DataType {#p35522488 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35522490 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
