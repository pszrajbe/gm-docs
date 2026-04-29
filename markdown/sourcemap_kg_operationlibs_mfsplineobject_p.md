##### SourceMap Property (MFSpline - Keigan Grid) {#t382492 .heading5}

The SourceMap property specifies the input map used with the
[MFSpline](mfspline.htm "MFSpline Object (Keigan Grid)"){#h384936
.jumptemplate target="_self"} object. The Spline operation is designed
for use with a map of contour data, in which the cell values of contours
give elevation, and all other cells have value
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

Especially when contours are close together, results can be improved by
reducing the data density of the source layer. This can be done by
sampling the source layer and reducing the number of non-Void values.

## Syntax {#p35532723 .heading2 fragmentid="5002"}

`object.SourceMap`{.monospace}

## Elements {#p35532725 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSpline](mfspline.htm "MFSpline Object (Keigan Grid)"){#h384936_2
.jumptemplate target="_self"} object.

*object*

## DataType {#p35532729 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35532731 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
