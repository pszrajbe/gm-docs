### MFFindAmbiguousFlow Object (Keigan Grid) {#t382061 .heading3}

The FindAmbiguousFlow operation was developed as part of a collection of
operations used for hydrological analysis. It is intended for use with a
map of flow direction values, such as that produced by the
[FlowDirection](mfflowdirection.htm "MFFlowDirection Object (Keigan Grid)"){#h384816
.jumptemplate target="_self"} operation. In such a map, the cell values
indicate the direction that run-off would flow over the plot of land
represented by that cell.

Valid values for a flow direction map are:

- [1 - Eastward flow]{#p35303683}
- [2 - Southeastward flow]{#p35303684}
- [4 - Southward flow]{#p35303685}
- [8 - Southwestward flow]{#p35303686}
- [16 - Westward flow]{#p35303687}
- [32 - Northwestward flow]{#p35303688}
- [64 - Northward flow]{#p35303689}
- [128 - Northeastward flow]{#p35303690}

The FindAmbiguous flow operation checks the input map for valid values,
and issues an error message if invalid values are found.

The operation examines each cell in the input map, and identifies cells
that are, in flow terms, anomalous. A cell is considered anomalous if it
meets at least one of two conditions: (1) the cell contributes flow out
to more than one adjacent cell; or, (2) the cell both contributes and
receives flow from the same adjacent cell.

The output map is made up of cells with value Void (those cells with
non-anomalous flow) and cells with value 0 (those cells with anomalous
flow).

## Properties {#p35303694 .heading2 fragmentid="900"}

- [[ProgressIndicator](progressindicator_kg_operationlibs_mffindambiguousflowobject_p.htm "ProgressIndicator Property (MFFindAmbiguousFlow - Keigan Grid)"){#h385193
  .jumptemplate target="_self"}]{#p35303695}
- [[ResultMap](resultmap_kg_operationlibs_mffindambiguousflowobject_p.htm "ResultMap Property (MFFindAmbiguousFlow - Keigan Grid)"){#h385194
  .jumptemplate target="_self"}]{#p35303696}
- [[SourcesMap](sourcemap_kg_operationlibs_mffindambiguousflowobject_p.htm "SourceMap Property (MFFindAmbiguousFlow - Keigan Grid)"){#h385195
  .jumptemplate target="_self"}]{#p35303697}

The properties of the MFFindAmbiguousFlow object supply the following
information and controls:

- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35303699}
- [Define the output map.]{#p35303700}
- [Specify the input map.]{#p35303701}

## Methods {#p35303702 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mffindambiguousflowobject_m.htm "Execute Method (MFFindAmbiguousFlow - Keigan Grid)"){#h385196
  .jumptemplate target="_self"}]{#p35303703}

The Execute method results in a new map created according to the
properties of the MFFindAmbiguousFlow object.

## Remarks {#p35303705 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
