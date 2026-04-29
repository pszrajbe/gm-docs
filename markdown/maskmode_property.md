##### MaskMode Property (MFODensityInterpolation - Keigan Grid) {#t382298 .heading5}

The MaskMode  property specifies how the interpolator will use the
MaskMap.  There are two possible values:

- [gmgMaskModeInterpolateAll will  use only points within non-VOID cells
  inside the MaskMap but it will interpolate the entire surface.  This
  option is used so that when generating isolines there will not be any
  breaks.]{#p35332966}
- [gmgMaskModeInterpolateOnlyInside will use only points within non-VOID
  cells inside the MaskMap and it will only interpolate values inside
  the MaskMap.]{#p35332967}

## Syntax {#p35332968 .heading2 fragmentid="5002"}

`object.MaskMode`{.monospace}

## Elements {#p35332970 .heading2 fragmentid="321635"}

*object*

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35332973 .heading2 fragmentid="417352"}

Read-Write, gmgMaskMode

## Remarks {#p35332975 .heading2 fragmentid="146480"}

The default value is gmgMaskModeInterpolateOnlyInside.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
