### MFWarp2 Object (Keigan Grid) {#t382576 .heading3}

The MFWarp2 object produces an output map which has the data content of
the input map, redistributed to the map geometry and cell resolution of
the TargetGeometry and TargetResolution properties. The input map can be
stretched, compressed, rotated, or otherwise reshaped during this
process. Data values are redistributed according to one of four possible
methods.

The new map is constructed using an array of selected points in the
original map coordinate space that have been matched with points in the
new coordinate space. This array is defined by the
[TiePoints](tiepoints.htm "TiePoints Property (MFWarp2 - Keigan Grid)"){#h385963
.jumptemplate target="_self"} property.

In order to execute the Warp2 operation, the Sampling, SourceMap,
TargetGeometry, TargetResolution, and TiePoints properties must be
defined

## Properties {#p35369552 .heading2 fragmentid="900"}

- [[OutputPrecision](outputprecision_property_(mfwarp2).htm "OutputPrecision Property (MFWarp2 - Keigan Grid)"){#h382961
  .jumptemplate target="_self"}]{#p35369553}
- [[PreservationType](preservationtype_property.htm "PreservationType Property (MFWarp2 - Keigan Grid)"){#h382958
  .jumptemplate target="_self"}]{#p35369554}
- [[ProgressIndicator](progressindicator_gg_operationlibs_mfwarp2object_p.htm "ProgressIndicator Property (MFWarp2 - Keigan Grid)"){#h385964
  .jumptemplate target="_self"}]{#p35369555}
- [[ResultMap](resultmap_gg_operationlibs_mfwarp2object_p.htm "ResultMap Property (MFWarp2 - Keigan Grid)"){#h385965
  .jumptemplate target="_self"}]{#p35369556}
- [[Sampling](sampling_gg_operationlibs_mfwarp2object_p.htm "Sampling Property (MFWarp2 - Keigan Grid)"){#h385951
  .jumptemplate target="_self"}]{#p35369557}
- [[SourceMap](sourcemap_gg_operationlibs_mfwarp2object_p.htm "SourceMap Property (MFWarp2 - Keigan Grid)"){#h385966
  .jumptemplate target="_self"}]{#p35369558}
- [[TargetGeometry](targetgeometry.htm "TargetGeometry Property (MFWarp2 - Keigan Grid)"){#h385967
  .jumptemplate target="_self"}]{#p35369559}
- [[TargetResolution](targetresolution.htm "TargetResolution Property (MFWarp2 - Keigan Grid)"){#h385968
  .jumptemplate target="_self"}]{#p35369560}
- [[TiePoints](tiepoints.htm "TiePoints Property (MFWarp2 - Keigan Grid)"){#h385963_2
  .jumptemplate target="_self"}]{#p35369561}

The properties of the MFWarp2object provide the following information
and controls:

- [Determines how color or data is handled during the interpolation
  process.]{#p35369563}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35369564}
- [Identify the output map.]{#p35369565}
- [Specify the method of redistributing data values within the new,
  Warped coordinate system.]{#p35369566}
- [Identify the input map.]{#p35369567}
- [Define the map geometry of the output map.]{#p35369568}
- [Define the cell resolution of the output map.]{#p35369569}
- [Specify points for which coordinates are established in both the
  original and the new coordinate systems.]{#p35369570}

## Methods {#p35369571 .heading2 fragmentid="58763"}

- [[Execute](execute_gg_operationlibs_mfwarp2object_m.htm "Execute Method (MFWarp2 - Keigan Grid)"){#h385969
  .jumptemplate target="_self"}]{#p35369572}

The Execute method results in a new map created according to the
properties of the MFWarp2 object.

## Remarks {#p35369574 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
