##### Complexity Property (MFGeometry - Keigan Grid) {#t381215 .heading5}

The Complexity property defines which set of equations (first-order
polynomial, second-order polynomial, or third-order polynomial) is used
to build the map geometry.

Low Complexity (first-order polynomial equations) requires at least
three non-colinear reference points. Medium Complexity (second-order
polynomial equations) requires at least six non-colinear reference
points. High Complexity (third-order polynomial equations) requires at
least 10 non-colinear reference points.

If there are insufficient reference points for the selected Complexity,
an error message will result when the
[Build](build.htm "Build Method (MFGeometry - Keigan Grid)"){#h383891
.jumptemplate target="_self"} method is called.

## Syntax {#p35200907 .heading2 fragmentid="5002"}

`object.Complexity`{.monospace}

## Elements {#p35200909 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGeometry](mfgeometry.htm "MFGeometry Object (Keigan Grid)"){#h383238
.jumptemplate target="_self"} object.

## DataType {#p35200912 .heading2 fragmentid="417352"}

[MFPolynomialOrder](mfpolynomialorder.htm "MFPolynomialOrder Enumeration (Keigan Grid)"){#h383907
.jumptemplate target="_self"}

## Remarks {#p35200914 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
