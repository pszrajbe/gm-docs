##### MaximumEdgeLength Property (MFInterpolateTriangulation - Keigan Grid) {#t382225 .heading5}

MaximumEdgeLength defines the greatest distance two points can be apart
and still participate in the same triangle edge of the Triangulation
model. Triangle edges within the Triangulation model will never have a
length greater than this number.

## Syntax {#p35320181 .heading2 fragmentid="5002"}

`object.MaximumEdgeLength`{.monospace}

## Elements {#p35320183 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolateTriangulation](mfinterpolatetriangulation_object.htm "MFInterpolateTriangulation Object (Keigan Grid)"){#h383673
.jumptemplate target="_self"} object.

## DataType {#p35320186 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}; read-write

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35320188 .heading2 fragmentid="146480"}

Setting this value too low can result in an MFMap that is all VOID or
contains cells with VOID values. Setting this value requires knowledge
of the input data.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
