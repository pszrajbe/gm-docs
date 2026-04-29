### MFFindWatersheds Object (Keigan Grid) {#t382089 .heading3}

The FindWatersheds operation was developed as part of a collection of
operations used for hydrological analysis. It is intended for use with a
flow direction map, such as that produced by
[MFFlowDirection](mfflowdirection.htm "MFFlowDirection Object (Keigan Grid)"){#h384816
.jumptemplate target="_self"}, and a map identifying cells of ambiguous
flow, such as that produced by
[MFFindAmbiguousFlow](mffindambiguousflow.htm "MFFindAmbiguousFlow Object (Keigan Grid)"){#h384955
.jumptemplate target="_self"}. For each \"ambiguous flow\" cell, the
operation identifies all cells that contribute flow to the cell. This
set of contributing cells is considered to be a watershed, and is
assigned a unique output value. Each zone of the resulting output map
corresponds to a watershed.

## Properties {#p35304551 .heading2 fragmentid="900"}

- [[FlowMap](flowmap.htm "FlowMap Property (MFFindWatersheds - Keigan Grid)"){#h385229
  .jumptemplate target="_self"}]{#p35304552}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mffindwatershedsobject_p.htm "ProgressIndicator Property (MFFindWatersheds - Keigan Grid)"){#h385230
  .jumptemplate target="_self"}]{#p35304553}
- [[ResultMap](resultmap_kg_operationlibs_mffindwatershedsobject_p.htm "ResultMap Property (MFFindWatersheds - Keigan Grid)"){#h385219
  .jumptemplate target="_self"}]{#p35304554}
- [[SourceMap](sourcemap_kg_operationlibs_mffindwatershedsobject_p.htm "SourceMap Property (MFFindWatersheds - Keigan Grid)"){#h385231
  .jumptemplate target="_self"}]{#p35304555}

The properties of the MFFindWatersheds object supply the following
information and controls:

- [Define the input map of flow direction information.]{#p35304557}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35304558}
- [Define the output map.]{#p35304559}
- [Specify the input map identifying ambiguous flow cells.]{#p35304560}

## Methods {#p35304561 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mffindwatershedsobject_m.htm "Execute Method (MFFindWatersheds - Keigan Grid)"){#h385232
  .jumptemplate target="_self"}]{#p35304562}

The Execute method results in a new map created according to the
properties of the MFFindWatersheds object.

## Remarks {#p35304564 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
