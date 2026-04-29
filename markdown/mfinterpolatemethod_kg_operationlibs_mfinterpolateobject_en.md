##### MFInterpolateMethod Enumeration (Keigan Grid) {#t382202 .heading5}

The
[WeightingMethod](weightingmethod.htm "WeightingMethod Property (MFInterpolateIDW - Keigan Grid)"){#h385367
.jumptemplate target="_self"} property of the
[MFInterpolate](mfinterpolate.htm "MFInterpolate Object (Keigan Grid)"){#h384927
.jumptemplate target="_self"} object is of type MFInterpolateMethod. The
enumeration specifies the interpolation method used.

*mfInverse*

The new data value for a cell having value [![](arrowright.gif){#i388396
.expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} in the input map is calculated
using the equation:

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

![](385372.gif){#f385372 .embeddedgiffiletemplate height="70"
width="160" vspace="0" hspace="0" align="bottom" border="0"}

where:

![](385373.gif){#f385373 .embeddedgiffiletemplate height="111"
width="220" vspace="0" hspace="0" align="bottom" border="0"}

*mfInverseSquare*

The new data value for a cell having value
[![](arrowright.gif){#i388396_2 .expandicon
border="0"}Void](javascript:toggleBlock('388396_2') "Void"){#h388396_2
.expandingblocktemplate target="_self"} in the input map is calculated
using the equation:

::: {#d388396_2 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

![](385374.gif){#f385374 .embeddedgiffiletemplate height="75"
width="160" vspace="0" hspace="0" align="bottom" border="0"}

where\
![](385373.gif){#f385373_1 .embeddedgiffiletemplate height="111"
width="220" vspace="0" hspace="0" align="bottom" border="0"}

This interpolation gives relatively greater weight to the values of
cells closer to the target cell and lesser weight to the values of cells
farther from the target cell than does the Inverse method.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
