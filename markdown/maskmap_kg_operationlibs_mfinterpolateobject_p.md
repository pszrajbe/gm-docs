##### MaskMap Property (MFInterpolate - Keigan Grid) {#t382207 .heading5}

The MaskMap property specifies a mask map that defines the areas of the
input map for which interpolated values are calculated. Only those areas
of the input map corresponding to non-[![](arrowright.gif){#i388396
.expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} cells in the mask map will be
included in the interpolation. If no mask map is specified, the entire
input map is interpolated.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35524531 .heading2 fragmentid="5002"}

`object.MaskMap`{.monospace}

## Elements {#p35524533 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolate](mfinterpolate.htm "MFInterpolate Object (Keigan Grid)"){#h384927
.jumptemplate target="_self"} object.

## DataType {#p35524536 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35524538 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
