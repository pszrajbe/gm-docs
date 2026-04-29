##### BandwidthLayerMode Property (MFODensityInterpolation - Keigan Grid) {#t382288 .heading5}

The BandwidthLayerMode property specifies how the interpolator should
handle bandwidth.  Possible values will be:

- [gmgAdaptiveNearestNeighbor.  When this option is specified, an
  optimal bandwidth for every cell in the map.  Bandwidth is calculated
  by searching out k-nearest neighbors specified in the NearestNeighbors
  property and averaging those distances between the current cell and
  the points.  The resulting value is used as a search radius for the
  current cell.]{#p35331888}
- [gmgFixedCustom.  When this option is specified, the same bandwidth is
  applied throughout the map. The value is read from the
  CustomFixedBandWidth property.]{#p35331889}
- [gmgOutputAdaptiveBandwidth.  When this option is specified,,the
  interpolation specified by the kernel drop off shape will be disabled.
  For each cell it will return the average distance to the value
  specified in NearestNeighbors.  The output units will always be in
  Cells resolution.]{#p35331890}

## Syntax {#p35331891 .heading2 fragmentid="5002"}

`object.BandwidthLayerMode`{.monospace}

## Elements {#p35331893 .heading2 fragmentid="321635"}

*object*

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35331896 .heading2 fragmentid="417352"}

Read-Write, gmgBandwidthLayerMode

## Remarks {#p35331898 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
