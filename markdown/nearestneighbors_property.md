##### NearestNeighbors Property (MFODensityInterpolation - Keigan Grid) {#t382299 .heading5}

The NearestNeighbors property defines the number of nearest neighbors to
be used when the BandwidthLayerMode is set to gmgAdaptiveNearestNeighbor
or when using the CalculateAverageDistance method.

## Syntax {#p35333035 .heading2 fragmentid="5002"}

`object.NearestNeighbors`{.monospace}

## Elements {#p35333037 .heading2 fragmentid="321635"}

*object*

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35333040 .heading2 fragmentid="417352"}

Read-Write, Long

## Remarks {#p35333042 .heading2 fragmentid="146480"}

This property allows the user to specify the number of nearest neighbors
or k. The number of nearest neighbors affects the size of the bandwidth
of the kernel which influences the values within the kernel and,
therefore, the characteristics of the curve.  Valid values are integers
greater than zero.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
