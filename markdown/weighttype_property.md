##### WeightType Property (MFODensityInterpolation - Keigan Grid) {#t382302 .heading5}

The WeightType property specifies how the interpolator should handle
user-specified weights.  Possible values will be:

- [gmgAbsolute.  Absolute weight will take input weight values
  as-is.]{#p35333294}
- [gmgRelative.  Relative weight will adjust weight for every point so
  that the sum of adjusted weights is one..]{#p35333295}
- [Syntax]{#p35333296}

`object.WeightType`{.monospace}

## Elements {#p35333298 .heading2 fragmentid="321635"}

*object*

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35333301 .heading2 fragmentid="417352"}

Read-Write, gmgWeightType

## Remarks {#p35333303 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
