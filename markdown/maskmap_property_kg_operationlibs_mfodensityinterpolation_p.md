##### MaskMap Property (MFODensityInterpolation - Keigan Grid) {#t382297 .heading5}

The MaskMap  property specifies a Mask Map.  This property is a Geomedia
Grid layer and is used in conjunction with the MaskMode property to
specify the region  in which points will be used by the interpolator to
calculate cell values.  If no MaskMap is specified, then points from the
entire study area will be used.  The MaskMode property is used to
determine the interpolation region based on the MaskMap..

## Syntax {#p35332957 .heading2 fragmentid="5002"}

`object.MaskMap`{.monospace}

## Elements {#p35332959 .heading2 fragmentid="321635"}

*object*

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35332962 .heading2 fragmentid="417352"}

Read-Write, IMFMap

## Remarks {#p35332964 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
