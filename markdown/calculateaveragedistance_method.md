##### CalculateAverageDistance Method (MFODensityInterpolation - Keigan Grid) {#t382285 .heading5}

The CalculateAverageDistance  method calculates the average distances
between k nearest neighbors for all points and then averages all the
averages. The formula to accomplish this is:

average distance  =   ![](385532.gif){#f385532 .embeddedgiffiletemplate
height="92" width="130" vspace="0" hspace="0" align="bottom" border="0"}

Where k is the *NumberOfNearestNeighbor*,

N  is the number of points within the area of interest.

## Syntax {#p35331796 .heading2 fragmentid="5002"}

`object.CalculateAverageDistance`{.monospace}

## Elements {#p35331798 .heading2 fragmentid="321635"}

**object**

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## Remarks {#p35331801 .heading2 fragmentid="146480"}

This is a helper function to aid the user in deciding an intelligent
bandwidth value to use for the CustomFixedBandwidth property.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
