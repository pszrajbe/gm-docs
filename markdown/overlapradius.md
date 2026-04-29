##### OverlapRadius Property (MFSpline - Keigan Grid) {#t382489 .heading5}

The OverlapRadius property defines the distance (measured in cells)
beyond the
[BlockRadius](blockradius.htm "BlockRadius Property (MFSpline - Keigan Grid)"){#h385824
.jumptemplate target="_self"} size that defines a square search window
within which the operation searches for non-VOID data values used to
calculate the spline. The operation searches outward from the center
cell of the block, and stops when it finds data points equal to the
[SufficientSamples](sufficientsamples.htm "SufficientSamples Property (MFSpline - Keigan Grid)"){#h385830
.jumptemplate target="_self"} parameter, or when it exhausts all the
cells within the square defined by the OverlapRadius value plus
BlockRadius value,, whichever occurs first. Increase the window size for
widely-spaced data; decrease the window size for closely-spaced data.
Increase the number of
[SufficientSamples](sufficientsamples.htm "SufficientSamples Property (MFSpline - Keigan Grid)"){#h385830_2
.jumptemplate target="_self"} for highly-variable data; decrease the
number of
[SufficientSamples](sufficientsamples.htm "SufficientSamples Property (MFSpline - Keigan Grid)"){#h385830_3
.jumptemplate target="_self"} for very sparse data.

For each non-Void cell in the Source map, an initial sampling window,
three cells on a side and centered on the non-Void cell, is considered.
If the number of non-Void cells within the window is less than that
specified by the
[SufficientSamples](sufficientsamples.htm "SufficientSamples Property (MFSpline - Keigan Grid)"){#h385830_4
.jumptemplate target="_self"} property, a new window, five cells on a
side and centered on the non-Void cell, is considered. This process
continues until a sampling window is found that either contains a number
of non-Void cells equal to or greater than the number specified by the
[SufficientSamples](sufficientsamples.htm "SufficientSamples Property (MFSpline - Keigan Grid)"){#h385830_5
.jumptemplate target="_self"} property, or until the sampling window has
sides equal to two times the OverlapRadius value, plus one.

Larger values for OverlapRadius will give better results, but will also
place greater demands on memory. If the value for OverlapRadius is such
to include the entire map, the size of the scanning window will, by
default, always be determined by the
[SufficientSamples](sufficientsamples.htm "SufficientSamples Property (MFSpline - Keigan Grid)"){#h385830_6
.jumptemplate target="_self"} property. That is, the scanning window for
each point will be large enough to include the specified number of
points.

## Syntax {#p35351509 .heading2 fragmentid="5002"}

`object.OverlapRadius`{.monospace}

## Elements {#p35351511 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSpline](mfspline.htm "MFSpline Object (Keigan Grid)"){#h384936
.jumptemplate target="_self"} object.

*object*

## DataType {#p35351515 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"}.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35351517 .heading2 fragmentid="146480"}

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
