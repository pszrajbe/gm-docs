##### KernelDropOffShape Property (MFODensityInterpolation - Keigan Grid) {#t382296 .heading5}

The KernelDropOffShape property specifies the kernel to use for
interpolation. The possible drop-off shapes formula are:

This property specifies the kernel to use for interpolation. The
possible drop-off shapes formula are:

- [gmgQuartic]{#p35332826}

  --------- ----------------------------------------------------------------------------------------------------------------------------
  g(xj) =   ![](385543.gif){#f385543 .embeddedgiffiletemplate height="68" width="250" vspace="0" hspace="0" align="bottom" border="0"}
  --------- ----------------------------------------------------------------------------------------------------------------------------

- [gmgUniform]{#p35332833}

  --------- ---------------------------------------------------------------------------------------------------------------------------
  g(xj) =   ![](385544.gif){#f385544 .embeddedgiffiletemplate height="61" width="86" vspace="0" hspace="0" align="bottom" border="0"}
  --------- ---------------------------------------------------------------------------------------------------------------------------

- [gmgTriangular]{#p35332840}

  --------- ----------------------------------------------------------------------------------------------------------------------------
  g(xj) =   ![](385545.gif){#f385545 .embeddedgiffiletemplate height="62" width="168" vspace="0" hspace="0" align="bottom" border="0"}
  --------- ----------------------------------------------------------------------------------------------------------------------------

- [gmgExponential]{#p35332847}

  --------- ----------------------------------------------------------------------------------------------------------------------------
  g(xj) =   ![](385546.gif){#f385546 .embeddedgiffiletemplate height="61" width="141" vspace="0" hspace="0" align="bottom" border="0"}
  --------- ----------------------------------------------------------------------------------------------------------------------------

Where

  ------- -------------------------------------------
  N       number of incidents within the study area
  h       bandwidth
  Xj      point of evaluation
  Dij     distance from xj to the incident pi
  Ii      intensity associated with the incident pi
  Wi      weight associated with the incident pi
  g(xj)   interpolated density value at xj
  ------- -------------------------------------------

## Syntax {#p35332891 .heading2 fragmentid="5002"}

`object.KernelDropOffShape`{.monospace}

## Elements {#p35332893 .heading2 fragmentid="321635"}

*object*

Required. The
[MFODensityInterpolation](mfodensityinterpolation_object.htm "MFODensityInterpolation Object (Keigan Grid)"){#h384930
.jumptemplate target="_self"} object.

## DataType {#p35332896 .heading2 fragmentid="417352"}

Read-Write, gmgDropOffShape

## Remarks {#p35332898 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
