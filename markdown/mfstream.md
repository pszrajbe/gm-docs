### MFStream Object (Keigan Grid) {#t382514 .heading3}

The Stream operation was developed as part of a collection of operations
used for hydrological analysis. It produces a map of a stream network in
which each stream segment has a unique value. A stream segment is
defined as the portion of a stream bounded by tributary junctions, a
head, or an outlet.

MFStream uses as input a map of flow direction values, such as that
produced by the
[FlowDirection](mfflowdirection.htm "MFFlowDirection Object (Keigan Grid)"){#h384816
.jumptemplate target="_self"} operation, and a streamline map that
identifies the stream network..

In the flow direction map, the cell values indicate the direction that
run-off would flow over the plot of land represented by that cell.

Valid values for a flow direction map are:

- [1 - Eastward flow]{#p35532745}
- [2 - Southeastward flow]{#p35532746}
- [4 - Southward flow]{#p35532747}
- [8 - Southwestward flow]{#p35532748}
- [16 - Westward flow]{#p35532749}
- [32 - Northwestward flow]{#p35532750}
- [64 - Northward flow]{#p35532751}
- [128 - Northeastward flow]{#p35532752}

The Stream operation checks the input map for valid values, and issues
an error message if invalid values are found.

The streamline map cells values are either [![](arrowright.gif){#i388396
.expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} - no stream - or \"1\" - stream.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Properties {#p35532755 .heading2 fragmentid="900"}

- [FlowDirectionMap]{#p35532756}
- [[ProgressIndicator](progressindicator_kg_operationlibs_mfstreamobject_p.htm "ProgressIndicator Property (MFStream - Keigan Grid)"){#h385876
  .jumptemplate target="_self"}]{#p35532757}
- [[ResultMap](resultmap_kg_operationlibs_mfstreamobject_p.htm "ResultMap Property (MFStream - Keigan Grid)"){#h385877
  .jumptemplate target="_self"}]{#p35532758}
- [[StreamLineMap](streamlinemap.htm "StreamLineMap Property (MFStream - Keigan Grid)"){#h385878
  .jumptemplate target="_self"}]{#p35532759}

The properties of the MFStream object supply the following information
and controls:

- [Specify the input map of flow direction values.]{#p35532761}
- [Indicate the computational progress of the operation and allow
  cancellation.]{#p35532762}
- [Define the output map of stream segments.]{#p35532763}
- [Specify the input map identifying the location of the stream
  network.]{#p35532764}

## Methods {#p35532765 .heading2 fragmentid="58763"}

- [[Execute](execute_kg_operationlibs_mfstreamobject_m.htm "Execute Method (MFStream - Keigan Grid)"){#h385879
  .jumptemplate target="_self"}]{#p35532766}

The Execute method results in a new map created according to the
properties of the MFStream object.

## Remarks {#p35532768 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
