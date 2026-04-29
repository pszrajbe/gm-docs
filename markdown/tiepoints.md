##### TiePoints Property (MFWarp2 - Keigan Grid) {#t382591 .heading5}

The TiePoints property defines an array of points in the original map
coordinate space that have been matched with the new coordinate space.
These points are obtained in a three step process.

First, points are sampled around the perimeter of the input map and
their location in the new coordinate space determined.

Second, a rectangular area capable of containing the result map is
defined in the target coordinate space..

Third, every thirty-second point of the new, rectangular area is
sampled, and the corresponding coordinates in the original coordinate
space are determined. These points make up the array of the TiePoints
property.

## Syntax {#p35369763 .heading2 fragmentid="5002"}

`object.TiePoints`{.monospace}

## Elements {#p35369765 .heading2 fragmentid="321635"}

*object*

Required. The
[MFWarp2](mfwarp2.htm "MFWarp2 Object (Keigan Grid)"){#h384940
.jumptemplate target="_self"} object.

## DataType {#p35369768 .heading2 fragmentid="417352"}

[MFRefPoint](mfrefpoint.htm "MFRefPoint Object (Keigan Grid)"){#h383708
.jumptemplate target="_self"}.

## Remarks {#p35369770 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
