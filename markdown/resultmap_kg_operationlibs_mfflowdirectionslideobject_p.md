##### ResultMap Property (MFFlowDirectionSlide - Keigan Grid) {#t382124 .heading5}

The ResultMap property defines the output map showing a network of
steepest paths. Values have the following meanings:

- [1 - Eastward direction]{#p35306296}
- [2 - Southeastward direction]{#p35306297}
- [4 - Southward direction]{#p35306298}
- [8 - Southwestward direction]{#p35306299}
- [16 - Westward direction]{#p35306300}
- [32 - Northwestward direction]{#p35306301}
- [64 - Northward direction]{#p35306302}
- [128 - Northeastward direction]{#p35306303}

If there is a tie for steepest direction, the cell value is the sum of
those values. For example, if the slopes in both the northern and
northeastern directions are \"steepest,\" the cell is assigned a value
64 + 128 = 192.

## Syntax {#p35306305 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35306307 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFlowDirectionSlide](mfflowdirectionslide.htm "MFFlowDirectionSlide Object (Keigan Grid)"){#h384958
.jumptemplate target="_self"} object.

## DataType {#p35306310 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35306312 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
