##### ReprojectCopy Method (Layer - Grid Analysis) {#t380613 .heading5}

The ReprojectCopy method reprojects and copies a sourceFeature into a
targetStudyArea. Note: This method mimics the Grid \> Study Area \>
Reproject/Copy command in Grid Analysis.

## Syntax {#p34448524 .heading2 fragmentid="5002"}

`object.ReprojectCopy(sourceFeature, targetStudyArea, interpolationMethod, preservationType, outputPrecision)`{.monospace}

## Elements {#p34448526 .heading2 fragmentid="321635"}

`o`{.monospace}*bject*

Required. The
[Layer](LayerObject.htm "Layer Object (Grid Analysis)"){#h386503
.jumptemplate target="_self"} object.

*sourceFeature*

The
[MFFeature](mffeature.htm "MFFeature ObjecMFFeature Object (Grid Analysis)"){#h382956
.jumptemplate target="_self"} object that defines which raster layer is
to be reprojected and copied into the targetStudyArea.

*targetStudyArea*

The
[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (Grid Analysis)"){#h382951
.jumptemplate target="_self"} object that defines which Study Area to
use as the destination Study Area.

*interpolationMethod*

The
[InterpolationMethod](interpolation.htm "Interpolation Property (MFFeature - Grid Analysis)"){#h382957
.jumptemplate target="_self"} value that defines which interpolation
method is used during the Reprojection process.  For more information on
interpolation methods, see **Reproject/Copy** (Study Area \>
Reproject/Copy) in the Grid Analysis Help.

*preservationType*

The
[PreservationType](preservationtype_property.htm "PreservationType Property (MFWarp2 - Keigan Grid)"){#h382958
.jumptemplate target="_self"} value that defines which preservation type
is used during the Reprojection process.  For more information on
preservation types, see
[Enumerations](mfwarpsampling_gg_operationlibs_mfwarp2object_en.htm "MFWarpSampling Enumeration (MFWarp2 - Keigan Grid)"){#h382959
.jumptemplate target="_self"}.

*outputPrecision*

A [![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"} value that defines the precision
of the interpolation result used during the Reprojection process.  For
more information on output precision, see
[OutputPrecision](outputprecision_property_(mfwarp2).htm "OutputPrecision Property (MFWarp2 - Keigan Grid)"){#h382961
.jumptemplate target="_self"}.

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Return Type {#p34448539 .heading2 fragmentid="267772"}

There is no return type for this method.

## Remarks {#p34448541 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
