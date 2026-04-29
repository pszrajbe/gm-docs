##### Tension Property (MFSpline - Keigan Grid) {#t382495 .heading5}

The Tension property provides a scaling factor on horizontal distances
used as input to the Spline operation.In general, a lower tension value
should be used with widely spaced contours, and a larger tension value
with closely spaced contours.

The default Tension value is \"42,\" which results in no scaling.
Tensions values should be greater than zero, and typically will fall in
the range of 20 to 80.

## Syntax {#p35534880 .heading2 fragmentid="5002"}

`object.Tension`{.monospace}

## Elements {#p35534882 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSpline](mfspline.htm "MFSpline Object (Keigan Grid)"){#h384936
.jumptemplate target="_self"} object.

*object.*

## DataType {#p35534886 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}.

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35534888 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
