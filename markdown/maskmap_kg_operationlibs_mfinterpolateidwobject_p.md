##### MaskMap Property (MFInterpolateIDW - Keigan Grid) {#t382192 .heading5}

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

## Syntax {#p35523019 .heading2 fragmentid="5002"}

`object.MaskMap`{.monospace}

## Elements {#p35523021 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolateIDW](mfinterpolateidw.htm "MFInterpolateIDW Object (Keigan Grid)"){#h384928
.jumptemplate target="_self"} object.

## DataType {#p35523024 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35523026 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
