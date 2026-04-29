##### InterpolationOutputPrecision Property (MFFeature - Grid Analysis) {#t380746 .heading5}

The InterpolationOutputPrecision property defines the precision used
during the reprojection process.  For more information on output
precision, see
[OutputPrecision](outputprecision_property_(mfwarp2).htm "OutputPrecision Property (MFWarp2 - Keigan Grid)"){#h382961
.jumptemplate target="_self"}.

## Syntax {#p34818882 .heading2 fragmentid="5002"}

`object.InterpolationOutputPrecision`{.monospace}

## Elements {#p34818884 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956
.jumptemplate target="_self"} object.

## DataType {#p34818887 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"} , read-write.

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p34818889 .heading2 fragmentid="146480"}

The default value is 0.000001.  The default value will make the
reprojection process act as it did, by default, before this enhancement.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
