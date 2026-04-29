##### CircularTolerance Property (MFInterpolateTriangulation - Keigan Grid) {#t382220 .heading5}

The CircularTolerance property is used to determine when two points
should be considered spatially equal. If two or more points fall within
the specified tolerance, only the first point in the list is added to
the Triangulation model.  Points falling within this distance of another
point are discarded.

## Syntax {#p35320022 .heading2 fragmentid="5002"}

`object.CircularTolerance`{.monospace}

## Elements {#p35320024 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolateTriangulation](mfinterpolatetriangulation_object.htm "MFInterpolateTriangulation Object (Keigan Grid)"){#h383673
.jumptemplate target="_self"} object.

## DataType {#p35320027 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}; read-write

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35320029 .heading2 fragmentid="146480"}

This CircularTolerance is in the units specified by the OutputPrecision
property. Using a circular tolerance that causes points to be discarded
can result in geometries that will not process because they contain
crossing lines.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
