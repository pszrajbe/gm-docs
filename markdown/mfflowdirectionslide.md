### MFFlowDirectionSlide Object (Keigan Grid) {#t382116 .heading3}

The FlowDirectionSlide operation uses as input a map of continuous data
values such as a digital elevation model (DEM) and creates an output map
in which the cell values define a network of steepest paths. For each
cell, the slope of the line segment connecting the center of the cell
with the centers of the eight adjacent cells is computed, taking both
horizontal and vertical distance into consideration, where horizontal
distance is a function of the cell resolution, and vertical distance is
determined by the data values of the cells. The resulting slopes are
compared to identify the steepest direction out of the cell.

The grade tolerance used to define \"steepest,\" whether or not the
paths continue over flat areas, and the direction of the paths (uphill
or downhill) are all defined by the properties of the
MFFlowDirectionSlide object.

## Properties {#p35306079 .heading2 fragmentid="900"}

- [[PathDirection](pathdirection_kg_operationlibs_mfflowdirectionslideobject_p.htm "PathDirection Property (MFFlowDirectionSlide - Keigan Grid)"){#h385262
  .jumptemplate target="_self"}]{#p35306080}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfflowdirectionslideobject_p.htm "ProgressIndicator Property (MFFlowDirectionSlide - Keigan Grid)"){#h385263
  .jumptemplate target="_self"}]{#p35306081}
- [[ResultMap](resultmap_kg_operationlibs_mfflowdirectionslideobject_p.htm "ResultMap Property (MFFlowDirectionSlide - Keigan Grid)"){#h385264
  .jumptemplate target="_self"}]{#p35306082}
- [[SlidingOverFlatAreas](slidingoverflatareas_kg_operationlibs_mfflowdirectionslideobject_p.htm "SlidingOverFlatAreas Property (MFFlowDirectionSlide - Keigan Grid)"){#h385265
  .jumptemplate target="_self"}]{#p35306083}
- [[SourceMap](sourcemap_kg_operationlibs_mfflowdirectionslideobject_p.htm "SourceMap Property (MFFlowDirectionSlide - Keigan Grid)"){#h385266
  .jumptemplate target="_self"}]{#p35306084}
- [[Within](within_kg_operationlibs_mfflowdirectionslideobject_p.htm "Within Property (MFFlowDirectionSlide - Keigan Grid)"){#h385267
  .jumptemplate target="_self"}]{#p35306085}

The properties of the MFFlowDirectionSlide object supply the following
information and controls:

- [Determine whether the output paths are uphill or
  downhill.]{#p35306087}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35306088}
- [Define the output map.]{#p35306089}
- [Specify whether paths will continue over flat areas or will stop when
  a flat area is encountered.]{#p35306090}
- [Specify the input map.]{#p35306091}
- [Specify the percentage by which the grade of a path can deviate from
  the absolute steepest and still be considered steepest.]{#p35306092}

## Methods {#p35306093 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfflowdirectionslideobject_m.htm "Execute Method (MFFlowDirectionSlide - Keigan Grid)"){#h385268
  .jumptemplate target="_self"}]{#p35306094}

The Execute method results in a new map created according to the
properties of the MFFlowDirectionSlide object.

## Remarks {#p35306096 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
