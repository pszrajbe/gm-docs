##### NormalizationScheme Property (MFODensityInterpolation - Keigan Grid) {#t382300 .heading5}

The NormalizationScheme property allows the user to specify the
different normalization schemes to use for interpolation.  Possible
values will be:

- [gmgProbabilitySurface.  Probability surface will adjust the result
  map so that the sum of all cells = 100]{#p35333159}

  --------------------------------------------------------------------------------------------------------------------------- ---------
  ![](385551.gif){#f385551 .embeddedgiffiletemplate height="68" width="65" vspace="0" hspace="0" align="bottom" border="0"}   =  100%
  --------------------------------------------------------------------------------------------------------------------------- ---------

- [gmgDensitySurface.  Density surface will adjust the map so that the
  volume under the density surface is equal to the total number of
  incidents within the study area. However, if intensities Ii are used
  (see IntensityFieldIndex Property), and/or weights Wi are used (see
  WeightFieldIndex Property), then Density surface will adjust the map
  so that the volume under the density surface is equal to the
  cumulative intensity of all incidents within the study area, or the
  cumulative weight of all incidents within the study area, or the
  dot-product of the intensity vector Ii and the weight vector Wi, when
  both: intensities and weights, are used simultaneously. In this last
  case, if the weights are Relative (see WeightType property), then the
  dot-product is normalized by the cumulative weight of all incidents
  within the study area.]{#p35333166}

**IF**   (Ii  are not used)  **AND** (Wi  are not used  OR  Wi are
Relative)

**THEN**

  --------------------------------------------------------------------------------------------------------------------------- --------------------
  ![](385552.gif){#f385552 .embeddedgiffiletemplate height="80" width="69" vspace="0" hspace="0" align="bottom" border="0"}   =   (1/A)    \*  N
  --------------------------------------------------------------------------------------------------------------------------- --------------------

**ELSE**

**IF**   (Ii  are not used)  **AND** (Wi  are used  AND  Wi are
Absolute)

**THEN**

  --------------------------------------------------------------------------------------------------------------------------- ---------------- ---------------------------------------------------------------------------------------------------------------------------
  ![](385553.gif){#f385553 .embeddedgiffiletemplate height="80" width="69" vspace="0" hspace="0" align="bottom" border="0"}   =    (1/A)  \*   ![](385554.gif){#f385554 .embeddedgiffiletemplate height="52" width="42" vspace="0" hspace="0" align="bottom" border="0"}
  --------------------------------------------------------------------------------------------------------------------------- ---------------- ---------------------------------------------------------------------------------------------------------------------------

**ELSE**

**IF**   (Ii  are used)  **AND** (Wi  are not used)

**THEN**

  --------------------------------------------------------------------------------------------------------------------------- ---------------- ---------------------------------------------------------------------------------------------------------------------------
  ![](385555.gif){#f385555 .embeddedgiffiletemplate height="80" width="69" vspace="0" hspace="0" align="bottom" border="0"}   =    (1/A)  \*   ![](385556.gif){#f385556 .embeddedgiffiletemplate height="52" width="36" vspace="0" hspace="0" align="bottom" border="0"}
  --------------------------------------------------------------------------------------------------------------------------- ---------------- ---------------------------------------------------------------------------------------------------------------------------

**ELSE**

**IF**   (Ii  are used)  **AND**  (Wi  are used  AND  Wi are Absolute)

**THEN**

  --------------------------------------------------------------------------------------------------------------------------- ----------------- ---------------------------------------------------------------------------------------------------------------------------
  ![](385557.gif){#f385557 .embeddedgiffiletemplate height="80" width="69" vspace="0" hspace="0" align="bottom" border="0"}    =    (1/A)  \*   ![](385558.gif){#f385558 .embeddedgiffiletemplate height="52" width="85" vspace="0" hspace="0" align="bottom" border="0"}
  --------------------------------------------------------------------------------------------------------------------------- ----------------- ---------------------------------------------------------------------------------------------------------------------------

**ELSE**

**IF**   (Ii  are used)  **AND**  (Wi  are used  AND  Wi are Relative)

**THEN**

  --------------------------------------------------------------------------------------------------------------------------- ---------------- ----------------------------------------------------------------------------------------------------------------------------
  ![](385559.gif){#f385559 .embeddedgiffiletemplate height="80" width="69" vspace="0" hspace="0" align="bottom" border="0"}   =    (1/A)  \*   ![](385560.gif){#f385560 .embeddedgiffiletemplate height="102" width="88" vspace="0" hspace="0" align="bottom" border="0"}
  --------------------------------------------------------------------------------------------------------------------------- ---------------- ----------------------------------------------------------------------------------------------------------------------------

**END-IF**

where

N  is the number of incidents within the study area

A  is the area of a grid cell

li is the intensity value

Wi is the weight value

## Syntax {#p35333225 .heading2 fragmentid="5002"}

`object.NormalizationScheme`{.monospace}

## Elements {#p35333227 .heading2 fragmentid="321635"}

*object*

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35333230 .heading2 fragmentid="417352"}

Read-Write, gmgNormalizationScheme

## Remarks {#p35333232 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
