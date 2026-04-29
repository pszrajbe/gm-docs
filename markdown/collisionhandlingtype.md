##### CollisionHandlingType Property (MFFeature- GeoMedia Grid) {#t380865 .heading5}

#  {#p34873378 .heading1 fragmentid="1"}

The collision handling type allows custom handling of the rasterization
of point feature classes when more than one point falls within a cell.

## Syntax {#p34873380 .heading2 fragmentid="5002"}

*Object.***CollisionHandlingType**

## Elements {#p34873382 .heading2 fragmentid="321635"}

*Object*

Required. The
[MFFeature](mffeature_object.htm "MFFeature Object (GeoMedia Grid)"){#h382965
.jumptemplate target="_self"} object.

## Data Type {#p34873385 .heading2 fragmentid="24182"}

Read-Write,
[MFCollisionFunction](mfcollisionfunction_enumeration.htm "MFCollisionFunction Enumeration (GeoMedia Grid)"){#h382971
.jumptemplate target="_self"}

## Remarks {#p34873387 .heading2 fragmentid="146480"}

This property is only valid for point rasterization.  It will be ignored
if the feature being rasterized is not a point feature. Valid values for
this property are:

\- gmgReplace -- assigns the last point.This is the default.

\- gmgFirst -- assigns the first point.

\- gmgLast -- assigns the last point.  Note that this serves the same
function as gmgReplace.

\- gmgMaximum -- assigns the highest value.

\- gmgMinimum -- assigns the lowest value.

\- gmgMean -- assigns the mean (average) of the values.

\- gmgMedian -- assigns the median of the values.

\- gmgMode -- assigns the mode of the values.

\- gmgAdd -- assigns the sum of all values.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
