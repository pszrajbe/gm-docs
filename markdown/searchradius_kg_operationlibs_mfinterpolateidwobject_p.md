##### SearchRadius Property (MFInterpolateIDW - Keigan Grid) {#t382196 .heading5}

The SearchRadius property defines an interpolation window or
neighborhood. The data values of any non-[![](arrowright.gif){#i388396
.expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} cells within the specified
distance of a target cell (i.e., a cell in the input map having value
Void) will be used to calculate the new, interpolated value for that
cell.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35523046 .heading2 fragmentid="5002"}

`object.SearchRadius`{.monospace}

## Elements {#p35523048 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolateIDW](mfinterpolateidw.htm "MFInterpolateIDW Object (Keigan Grid)"){#h384928
.jumptemplate target="_self"} object.

## DataType {#p35523051 .heading2 fragmentid="417352"}

[MFDistance](mfdistance.htm "MFDistance Object (Keigan Grid)"){#h382980
.jumptemplate target="_self"}.

## Remarks {#p35523053 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
