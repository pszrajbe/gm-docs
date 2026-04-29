### MFAccumulation Object (Keigan Grid) {#t381947 .heading3}

The MFAccumulation operation is part of a collection of operations used
for hydrological analysis. It models runoff over a surface and
identifies and counts, for each cell in the input map, all cells that
would contribute flow to that cell. The value of each cell in the output
map is the number of cells contributing flow into that cell.

MFAccumulation uses as input a map representing the flow direction of
run-off over a surface, such as that produced by the
[MFFlowDirection](mfflowdirection.htm "MFFlowDirection Object (Keigan Grid)"){#h384816
.jumptemplate target="_self"} object. Valid values for such as map are:

- [1 - Eastward flow]{#p35266092}
- [2 - Southeastward flow]{#p35266093}
- [4 - Southward flow]{#p35266094}
- [8 - Southwestward flow]{#p35266095}
- [16 - Westward flow]{#p35266096}
- [32 - Northwestward flow]{#p35266097}
- [64 - Northward flow]{#p35266098}
- [128 - Northeastward flow]{#p35266099}

### Properties {#p35266100 .heading3 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mfaccumulationobject_p.htm "ProgressIndicator Property (MFAccumulation - Keigan Grid)"){#h385040
  .jumptemplate target="_self"}]{#p35266101}
- [[ResultMap](resultmap_kg_operationlibs_mfaccumulationobject_p.htm "ResultMap Property (MFAccumulation - Keigan Grid)"){#h385041
  .jumptemplate target="_self"}]{#p35266102}
- [[FlowDirectionMap](flowdirectionmap_kg_operationlibs_mfaccumulationobject_p.htm "FlowDirectionMap Property (MFAccumulation - Keigan Grid)"){#h385042
  .jumptemplate target="_self"}]{#p35266103}

The properties of the MFAccumulation object supply the following
information and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35266105}
- [Define the output map.]{#p35266106}
- [Specify the input map of flow direction values.]{#p35266107}

## Methods {#p35266108 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfaccumulationobject_m.htm "Execute Method (MFFAccumulation - Keigan Grid)"){#h385043
  .jumptemplate target="_self"}]{#p35266109}

The Execute method results in a new map created according to the
properties of the MFAccumulation object.

## Remarks {#p35266111 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
