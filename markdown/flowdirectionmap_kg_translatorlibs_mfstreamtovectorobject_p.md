##### FlowDirectionMap Property (MFStreamToVector - Keigan Grid) {#t382840 .heading5}

The FlowDirectionMap property defines a map of flow direction values
such as that produced by the
[MFFlowDirection](mfflowdirectionslide.htm "MFFlowDirectionSlide Object (Keigan Grid)"){#h384958
.jumptemplate target="_self"} object. Each cell value indicates the
direction run-off would flow over the terrain represented by the cell.

Valid values for a flow direction map are:

- [1 - Eastward flow]{#p35427008}
- [2 - Southeastward flow]{#p35427009}
- [4 - Southward flow]{#p35427010}
- [8 - Southwestward flow]{#p35427011}
- [16 - Westward flow]{#p35427012}
- [32 - Northwestward flow]{#p35427013}
- [64 - Northward flow]{#p35427014}
- [128 - Northeastward flow]{#p35427015}

If invalid values are found,.an error message is issued.

## Syntax {#p35427017 .heading2 fragmentid="5002"}

`object.FlowDirectionMap`{.monospace}

## Elements {#p35427019 .heading2 fragmentid="321635"}

*object*

Required. The
[MFStreamToVector](mfstreamtovector.htm "MFStreamToVector Object (Keigan Grid)"){#h385994
.jumptemplate target="_self"} object.

## DataType {#p35427022 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}

## Remarks {#p35427024 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
