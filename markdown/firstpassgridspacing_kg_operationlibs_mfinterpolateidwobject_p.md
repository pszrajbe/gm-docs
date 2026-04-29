##### FirstPassGridSpacing Property (MFInterpolateIDW - Keigan Grid) {#t382191 .heading5}

The FirstPassGridSpacing property defines the coarseness of the first
interpolation pass. When the property has value \"n,\" every nth cell,
moving from left to right and from top to bottom, is evaluated, and, if
the cell has value [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}, an interpolated value is
calculated. If the value of the FirstPassGridSpacing property is a
floating-point number, it will be rounded to the nearest integer value.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35523010 .heading2 fragmentid="5002"}

`object.FirstPassGridSpacing`{.monospace}

## Elements {#p35523012 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolateIDW](mfinterpolateidw.htm "MFInterpolateIDW Object (Keigan Grid)"){#h384928
.jumptemplate target="_self"} object.

## DataType {#p35523015 .heading2 fragmentid="417352"}

[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"}.

## Remarks {#p35523017 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
