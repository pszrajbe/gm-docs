#### MFPolynomialOrder Enumeration (Keigan Grid) {#t381102 .heading4}

The
[Complexity](complexity.htm "Complexity Property (MFGeometry - Keigan Grid)"){#h383740
.jumptemplate target="_self"} property of the
[MFGeometry](mfgeometry.htm "MFGeometry Object (Keigan Grid)"){#h383238
.jumptemplate target="_self"} object is of type MFPolynomialOrder. The
enumeration specifies the set of simultaneous equations used to build a
map geometry.

*mfFirstOrder*

A set of first order polynomial equations for building the least complex
map geometry. Appropriate for simple map geometries or large scale maps.
Requires at least 3 non-colinear map points.

*mfSecondOrder*

A set of second order polynomial equations for building a moderately
complex map geometry. Requires 6 to 9 non-colinear map points.

*mfThirdOrder*

A set of third order polynomial equations for building the most complex
map geometry. Requires at least 10 non-colinear map points.

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
