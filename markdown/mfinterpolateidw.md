### MFInterpolateIDW Object (Keigan Grid) {#t382185 .heading3}

The MFInterpolateIDW (Interpolate Inverse Distance Weighted) object
takes as input a map of sparse or discontinuous data, and uses a
two-pass interpolation to estimate the unknown data values. An
interpolation grid can be specified for the first pass; that is, when
the grid value is \"n,\" every nth cell is evaluated, and when the data
value for the cell is [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}, an interpolated value is
computed for it. On the second pass, values are interpolated for all
cells having value Void. The operation works best with semi-continuous
data such as contours, or remote sensing imagery with gaps.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

In order to execute the InterpolateIDW operation, the
[FirstPassGridSpacing](firstpassgridspacing_kg_operationlibs_mfinterpolateidwobject_p.htm "FirstPassGridSpacing Property (MFInterpolateIDW - Keigan Grid)"){#h385363
.jumptemplate target="_self"},
[OutputPrecision](outputprecision_kg_operationlibs_mfinterpolateidwobject_p.htm "OutputPrecision Property (MFInterpolateIDW - Keigan Grid)"){#h385364
.jumptemplate target="_self"},,
[SearchRadius](searchradius_kg_operationlibs_mfinterpolateidwobject_p.htm "SearchRadius Property (MFInterpolateIDW - Keigan Grid)"){#h385365
.jumptemplate target="_self"},
[SourceMap](sourcemap_kg_operationlibs_mfinterpolateidwobject_p.htm "SourceMap Property (MFInterpolateIDW - Keigan Grid)"){#h385366
.jumptemplate target="_self"}, and
[WeightingMethod](weightingmethod.htm "WeightingMethod Property (MFInterpolateIDW - Keigan Grid)"){#h385367
.jumptemplate target="_self"} properties must be defined. The
[MaskMap](maskmap_kg_operationlibs_mfinterpolateidwobject_p.htm "MaskMap Property (MFInterpolateIDW - Keigan Grid)"){#h385368
.jumptemplate target="_self"} property is optional.

## Properties {#p35524454 .heading2 fragmentid="900"}

- [[FirstPassGridSpacing](firstpassgridspacing_kg_operationlibs_mfinterpolateidwobject_p.htm "FirstPassGridSpacing Property (MFInterpolateIDW - Keigan Grid)"){#h385363_2
  .jumptemplate target="_self"}]{#p35524455}
- [[MaskMap](maskmap_kg_operationlibs_mfinterpolateidwobject_p.htm "MaskMap Property (MFInterpolateIDW - Keigan Grid)"){#h385368_2
  .jumptemplate target="_self"}]{#p35524456}
- [[OutputPrecision](outputprecision_kg_operationlibs_mfinterpolateidwobject_p.htm "OutputPrecision Property (MFInterpolateIDW - Keigan Grid)"){#h385364_2
  .jumptemplate target="_self"}]{#p35524457}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfinterpolateidwobject_p.htm "ProgressIndicator Property (MFInterpolateIDW - Keigan Grid)"){#h385369
  .jumptemplate target="_self"}]{#p35524458}
- [[ResultMap](resultmap_kg_operationlibs_mfinterpolateidwobject_p.htm "ResultMap Property (MFInterpolateIDW - Keigan Grid)"){#h385370
  .jumptemplate target="_self"}]{#p35524459}
- [[SearchRadius](searchradius_kg_operationlibs_mfinterpolateidwobject_p.htm "SearchRadius Property (MFInterpolateIDW - Keigan Grid)"){#h385365_2
  .jumptemplate target="_self"}]{#p35524460}
- [[SourceMap](sourcemap_kg_operationlibs_mfinterpolateidwobject_p.htm "SourceMap Property (MFInterpolateIDW - Keigan Grid)"){#h385366_2
  .jumptemplate target="_self"}]{#p35524461}
- [[WeightingMethod](weightingmethod.htm "WeightingMethod Property (MFInterpolateIDW - Keigan Grid)"){#h385367_2
  .jumptemplate target="_self"}]{#p35524462}

The properties of the MFInterpolateIDW object provide the following
information and controls:

- [Specify the coarseness of the first pass of the
  interpolation.]{#p35524464}
- [Define which areas of the input map are to be
  interpolated.]{#p35524465}
- [Define the precision of the interpolated values.]{#p35524466}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35524467}
- [Define the output map.]{#p35524468}
- [Define the window or neighborhood for values used in the
  interpolation.]{#p35524469}
- [Specify the input map.]{#p35524470}
- [Specify which of two interpolation weighting methods are
  used.]{#p35524471}

## Methods {#p35524472 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfinterpolateidwobject_m.htm "Execute Method (MFInterpolateIDW - Keigan Grid)"){#h385371
  .jumptemplate target="_self"}]{#p35524473}

The Execute methods results in a new map being created according to the
properties of the MFInterpolateIDW object.

## Remarks {#p35524475 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
