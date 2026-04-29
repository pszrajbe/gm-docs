##### FlowAccumulation Property (MFFindArea - Keigan Grid) {#t382074 .heading5}

The FlowAccumulation property defines a raster map of flow accumulation
values, such as produced by the
[MFAccumulation](mfaccumulation.htm "MFAccumulation Object (Keigan Grid)"){#h384914
.jumptemplate target="_self"} object, used as input for the operation.
The map is based on modeling the flow of runoff over a surface, with the
value of each cell equal to the number of cells contributing flow into
that cell. This value can also be interpreted as the area (in cells) of
the drainage basin upstream from that cell.

## Syntax {#p35304322 .heading2 fragmentid="5002"}

`object.FlowAccumulation`{.monospace}

## Elements {#p35304324 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFindArea](mffindarea.htm "MFFindArea Object (Keigan Grid)"){#h384956
.jumptemplate target="_self"} object.

## DataType {#p35304327 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35304329 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
