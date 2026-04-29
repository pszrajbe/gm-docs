##### FirstPassGridSpacing Property (MFInterpolate - Keigan Grid) {#t382206 .heading5}

The FirstPassGridSpacing property defines the coarseness of the first
interpolation pass. When the property has value \"n,\" every nth cell,
moving from left to right and from top to bottom, is evaluated, and, if
the cell has value \"Void,\" an interpolated value is calculated. If the
value of the FirstPassGridSpacing property is a floating-point number it
will be rounded to the nearest integer value.

## Syntax {#p35318588 .heading2 fragmentid="5002"}

`object.FirstPassGridSpacing`{.monospace}

## Elements {#p35318590 .heading2 fragmentid="321635"}

*object*

Required. The
[MFInterpolate](mfinterpolate.htm "MFInterpolate Object (Keigan Grid)"){#h384927
.jumptemplate target="_self"} object.

## DataType {#p35318593 .heading2 fragmentid="417352"}

[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"}.

## Remarks {#p35318595 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
