### MFReverse Object (Keigan Grid) {#t382379 .heading3}

The Reverse operation was developed as part of a collection of
operations used for hydrological analysis. It uses as input a map of
flow direction values such as that produced by the
[MFFlowDirection](mfflowdirection.htm "MFFlowDirection Object (Keigan Grid)"){#h384816
.jumptemplate target="_self"} object. It produces a map of values
indicating the directions from which runoff would flow into the area
represented by the cell.

- [1 - Flow from the cell to the east]{#p35340429}
- [2 - Flow from the cell to the southeast]{#p35340430}
- [4 -Flow from the cell to the south]{#p35340431}
- [8 - Flow from the cell to the southwest]{#p35340432}
- [16 - Flow from the cell to the west]{#p35340433}
- [32 - Flow from the cell to the northwest]{#p35340434}
- [64 - Flow from the cell to the north]{#p35340435}
- [128 - Flow from the cell to the northeast]{#p35340436}

## Properties {#p35340437 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mfreverseobject_p.htm "ProgressIndicator Property (MFReverse - Keigan Grid)"){#h385677
  .jumptemplate target="_self"}]{#p35340438}
- [[ResultMap](resultmap_kg_operationlibs_mfreverseobject_p.htm "ResultMap Property (MFReverse - Keigan Grid)"){#h385678
  .jumptemplate target="_self"}]{#p35340439}
- [[SourceMap](sourcemap_kg_operationlibs_mfreverseobject_p.htm "SourceMap Property (MFReverse - Keigan Grid)"){#h385679
  .jumptemplate target="_self"}]{#p35340440}

The properties of the MFReverse object supply the following information
and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35340442}
- [Define the output map.]{#p35340443}
- [Specify the input map.]{#p35340444}

## Methods {#p35340445 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfreverseobject_m.htm "Execute Method (MFReverse - Keigan Grid)"){#h385680
  .jumptemplate target="_self"}]{#p35340446}

The Execute method results in a new map created according to the
properties of the MFReverse object.

## Remarks {#p35340448 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
