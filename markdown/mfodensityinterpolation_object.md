### MFODensityInterpolation Object (Keigan Grid) {#t382283 .heading3}

The MFODensityInterpolation service object uses a variety of kernel
shapes (either un-weighted or weighted) to create a continuous surface
from sparse data or discrete data points.  It computes values for VOID
areas, based on the values and proximity of neighboring points.

This command is ideally suited for extracting geographic concentrations
or hotspots from sparse data sets. Specifically, Density interpolation
simplifies complex spatial point patterns by creating a surface of
density values in which the density at each location reflects the
concentration of points in the surrounding area. With this
representation, analysts are able to see how incident densities vary
within a geographic area.

## Properties {#p35331204 .heading2 fragmentid="900"}

- [[BandwidthLayerMode](bandwidthlayermode_property.htm "BandwidthLayerMode Property (MFODensityInterpolation - Keigan Grid)"){#h385513
  .jumptemplate target="_self"}]{#p35331205}
- [[CellResolution](cellresolution_property_kg_operationlibs_mfodensityinterpolation_p.htm "CellResolution Property (MFODensityInterpolation - Keigan Grid)"){#h385514
  .jumptemplate target="_self"}]{#p35331206}
- [[CustomFixedBandwidth](customfixedbandwidth_property.htm "CustomFixedBandwidth Property (MFODensityInterpolation - Keigan Grid)"){#h385515
  .jumptemplate target="_self"}]{#p35331207}
- [[InputDataExtents](inputdataextents_property_kg_operationlibs_mfodensityinterpolation_p.htm "InputDataExtents Property (MFODensityInterpolation - Keigan Grid)"){#h385516
  .jumptemplate target="_self"}]{#p35331208}
- [[InputGeometryFieldName](inputgeometryfieldname_property.htm "InputGeometryFieldName Property (MFODensityInterpolation - Keigan Grid)"){#h385517
  .jumptemplate target="_self"}]{#p35331209}
- [[InputRecordset](inputrecordset_property.htm "InputRecordset Property (MFODensityInterpolation - Keigan Grid)"){#h385518
  .jumptemplate target="_self"}]{#p35331210}
- [[InputIntensityFieldName](inputintensityfieldname_property.htm "InputIntensityFieldName Property (MFODensityInterpolation - Keigan Grid)"){#h385519
  .jumptemplate target="_self"}]{#p35331211}
- [[InputWeightFieldName](inputweightfieldname_property.htm "InputWeightFieldName Property (MFODensityInterpolation - Keigan Grid)"){#h385520
  .jumptemplate target="_self"}]{#p35331212}
- [[KernelDropOffShape](kerneldropoffshape_property.htm "KernelDropOffShape Property (MFODensityInterpolation - Keigan Grid)"){#h385521
  .jumptemplate target="_self"}]{#p35331213}
- [[MaskMap](maskmap_property_kg_operationlibs_mfodensityinterpolation_p.htm "MaskMap Property (MFODensityInterpolation - Keigan Grid)"){#h385522
  .jumptemplate target="_self"}]{#p35331214}
- [[MaskMode](maskmode_property.htm "MaskMode Property (MFODensityInterpolation - Keigan Grid)"){#h385523
  .jumptemplate target="_self"}]{#p35331215}
- [[NearestNeighbors](nearestneighbors_property.htm "NearestNeighbors Property (MFODensityInterpolation - Keigan Grid)"){#h385524
  .jumptemplate target="_self"}]{#p35331216}
- [[NormalizationScheme](normalizationscheme_property.htm "NormalizationScheme Property (MFODensityInterpolation - Keigan Grid)"){#h385525
  .jumptemplate target="_self"}]{#p35331217}
- [[ProgressIndicator](progressindicator_property_kg_operationlibs_mfodensityinterpolation_p.htm "ProgressIndicator Property (MFODensityInterpolation - Keigan Grid)"){#h385526
  .jumptemplate target="_self"}]{#p35331218}
- [[WeightType](weighttype_property.htm "WeightType Property (MFODensityInterpolation - Keigan Grid)"){#h385527
  .jumptemplate target="_self"}]{#p35331219}
- [[ResultMap](resultmap_property_kg_operationlibs_mfodensityinterpolation_p.htm "ResultMap Property (MFODensityInterpolation - Keigan Grid)"){#h385528
  .jumptemplate target="_self"}]{#p35331220}
- [[ResultMapUnits](resultmapunits_property.htm "ResultMapUnits Property (MFODensityInterpolation - Keigan Grid)"){#h385529
  .jumptemplate target="_self"}]{#p35331221}

The properties of the MFODensityInterpolation object provide the
following information and controls:

- [Specifies how the interpolator should handle bandwidth.]{#p35331223}
- [Specifies the cell resolution used to determine the size of the
  ResultMap.]{#p35331224}
- [Specifies a custom fixed bandwidth.]{#p35331225}
- [Defines the extents of the data in the InputRecordset.]{#p35331226}
- [Specifies the geometry field name with in the InputRecordset.  This
  field must be of type gdbSpatial and subtype of gdbPoint.]{#p35331227}
- [Specifies a Recordset containing the source point data.]{#p35331228}
- [Specifies the name of the GField in the InputRecordset which contains
  the  intensity value.]{#p35331229}
- [Specifies the name of the GField in the inputRecordset which contains
  the weight value.]{#p35331230}
- [Specifies the kernel to use for interpolation.]{#p35331231}
- [Specifies a Mask Map.]{#p35331232}
- [Specifies how the interpolator will use the MaskMap.]{#p35331233}
- [defines the number of nearest neighbors to be used when the
  BandwidthLayerMode is set to gmgAdaptiveNearestNeighbor or when using
  the CalculateAverageDistance method.]{#p35331234}
- [Specifies the different normalization schemes to use for
  interpolation.]{#p35331235}
- [Displays progress of the interpolation in the client side GUI by
  providing a reference to a call back object.]{#p35331236}
- [Specifies how the interpolator should handle user-specified
  weights.]{#p35331237}
- [The output map object which is the result from the density
  interpolation.]{#p35331238}
- [Specifies how the resulting data will be expressed.]{#p35331239}

## Methods {#p35331240 .heading2 fragmentid="58763"}

- [[CalculateAverageDistance](calculateaveragedistance_method.htm "CalculateAverageDistance Method (MFODensityInterpolation - Keigan Grid)"){#h385530
  .jumptemplate target="_self"}]{#p35331241}
- [[Execute](execute_method_kg_operationlibs_mfodensityinterpolation_m.htm "Execute Method (MFODensityInterpolation - Keigan Grid)"){#h385531
  .jumptemplate target="_self"}]{#p35331242}

The CalculateAverageDistance method calculates the average distances
between k nearest neighbors for all points and then averages all the
averages.

The Execute method results in a new map being created according to the
properties of the MFODensityInterpolation object.

## Remarks {#p35331245 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
