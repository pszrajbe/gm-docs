### MFSlide Object (Keigan Grid) {#t382469 .heading3}

The MFSlide object uses as input a map layer of surface elevations, such
as a DEM (Digital Elevation Model), and produces an output layer
defining a network of steepest paths. The grade tolerance used to define
\"steepest,\" whether or not the paths continue over flat areas, and the
direction of the paths (uphill or downhill) are all defined by the
properties of the MFSlide object.

## Properties {#p35350681 .heading2 fragmentid="900"}

- [[PathDirection](pathdirection_kg_operationlibs_mfslideobject_p.htm "PathDirection Property (MFSlide - Keigan Grid)"){#h385807
  .jumptemplate target="_self"}]{#p35350682}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfslideobject_p.htm "ProgressIndicator Property (MFSlide - Keigan Grid)"){#h385808
  .jumptemplate target="_self"}]{#p35350683}
- [[ResultMap](resultmap_kg_operationlibs_mfslideobject_p.htm "ResultMap Property (MFSlide - Keigan Grid)"){#h385809
  .jumptemplate target="_self"}]{#p35350684}
- [[SlidingOverFlatAreas](slidingoverflatareas_kg_operationlibs_mfslideobject_p.htm "SlidingOverFlatAreas Property (MFSlide - Keigan Grid)"){#h385810
  .jumptemplate target="_self"}]{#p35350685}
- [[SourceMap](sourcemap_kg_operationlibs_mfslideobject_p.htm "SourceMap Property (MFSlide - Keigan Grid)"){#h385811
  .jumptemplate target="_self"}]{#p35350686}
- [[Within](within_kg_operationlibs_mfslideobject_p.htm "Within Property (MFSlide - Keigan Grid)"){#h385812
  .jumptemplate target="_self"}]{#p35350687}

The properties of the MFSlide object provide the information and
controls to:

- [Determine whether the output paths are uphill or
  downhill.]{#p35350689}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35350690}
- [Define the output map.]{#p35350691}
- [Specify whether paths will continue over flat areas or will stop when
  a flat area is encountered.]{#p35350692}
- [Specify the input map.]{#p35350693}
- [Specify the percentage by which the grade of a path can deviate from
  the absolute steepest and still be considered steepest.]{#p35350694}

## Methods {#p35350695 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfslideobject_m.htm "Execute Method (MFSlide - Keigan Grid)"){#h385813
  .jumptemplate target="_self"}]{#p35350696}

The Execute method results in a new map created according to the
properties of the MFSlde object.

## Remarks {#p35350698 .heading2 fragmentid="146480"}

The MFSlide object produces a network map that can be used with the
MFSpread object to model the movement of substances or processes over
terrain, such as the movement of an oil spill or the propagation of a
wild fire.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
