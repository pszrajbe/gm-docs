##### FlowMap Property (MFFindWatersheds - Keigan Grid) {#t382093 .heading5}

The FlowMap property defines an input map of flow direction information,
such as that produced by
[MFFlowDirection](mfflowdirection.htm "MFFlowDirection Object (Keigan Grid)"){#h384816
.jumptemplate target="_self"}. Cell values indicate the direction of
run-off across terrain represented by the cell.

Valid values for the map defined by the FlowMap property are:

- [1 - Eastward flow]{#p35304575}
- [2 - Southeastward flow]{#p35304576}
- [4 - Southward flow]{#p35304577}
- [8 - Southwestward flow]{#p35304578}
- [16 - Westward flow]{#p35304579}
- [32 - Northwestward flow]{#p35304580}
- [64 - Northward flow]{#p35304581}
- [128 - Northeastward flow]{#p35304582}

## Syntax {#p35304583 .heading2 fragmentid="5002"}

`object.FlowMap`{.monospace}

## Elements {#p35304585 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFindWatersheds](mffindambiguousflow.htm "MFFindAmbiguousFlow Object (Keigan Grid)"){#h384955
.jumptemplate target="_self"} object.

## DataType {#p35304588 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35304590 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
