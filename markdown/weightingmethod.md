##### WeightingMethod Property (MFInterpolateIDW - Keigan Grid) {#t382198 .heading5}

The WeightingMethod property specifies whether the inverse or inverse
squares interpolation method is used to interpolate missing data values.
In the first case, a cell\'s contribution to the interpolated value will
be weighted according to the inverse of the distance between that cell
and the target cell. In the second case, the weighting factor will be
the square of the inverse of the distance. This second method greatly
emphasizes the influence of the closer cells, and de-emphasizes the
influence of cells further away.

## Syntax {#p35314592 .heading2 fragmentid="5002"}

`object.WeightingMethod`{.monospace}

## Elements {#p35314594 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolateIDW](mfinterpolateidw.htm "MFInterpolateIDW Object (Keigan Grid)"){#h384928
.jumptemplate target="_self"} object.

## DataType {#p35314597 .heading2 fragmentid="417352"}

[MFInterpolateMethod](mfinterpolatemethod_kg_operationlibs_mfinterpolateidwobject_en.htm "MFInterpolateMethod Enumeration (Keigan Grid)"){#h385385
.jumptemplate target="_self"}.

## Remarks {#p35314599 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
