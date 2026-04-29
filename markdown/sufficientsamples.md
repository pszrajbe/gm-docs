##### SufficientSamples Property (MFSpline - Keigan Grid) {#t382494 .heading5}

The SufficientSamples property, together with the
[SquareRadius](squareradius.htm "SquareRadius Property (MFSpline - Keigan Grid)"){#h385844
.jumptemplate target="_self"} property, determines the size of the
square roving window used to sample data points for input to the Spline
operation. The SufficientSamples property specifies the number of data
points within the window considered to be sufficient input for the
Spline calculation.

For each non-Void cell in the Source map, an initial sampling window,
three cells on a side and centered on the non-Void cell, is considered.
If the number of non-Void cells within the window is less than that
specified by the SufficientSamples property, a new window, five cells on
a side and centered on the non-Void cell, is considered. This process
continues until a sampling window is found that either contains a number
of non-Void cells equal to or greater than the number specified by the
SufficientSamples property, or until the sampling window has sides equal
to two times the
[SquareRadius](squareradius.htm "SquareRadius Property (MFSpline - Keigan Grid)"){#h385844_2
.jumptemplate target="_self"} value, plus one.

Often, the optimal values for Spline parameters are arrived at through a
process of experimentation. The larger the value of the
SufficientSamples property (up to the total number of data points in the
source map), the better the quality of the results, and the greater the
time required to obtain those results. Barring other considerations, it
is reasonable to start with a value of 20, and adjust that depending on
the results.

## Syntax {#p35351805 .heading2 fragmentid="5002"}

`object.SufficientSamples`{.monospace}

## Elements {#p35351807 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSplineobject](mfspline.htm "MFSpline Object (Keigan Grid)"){#h384936
.jumptemplate target="_self"}.

*object.*

## DataType {#p35351811 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"}, positive.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35351813 .heading2 fragmentid="146480"}

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
