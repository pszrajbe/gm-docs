##### SlidingOverFlatAreas Property (MFFlowDirectionSlide - Keigan Grid) {#t382125 .heading5}

When the SlidingOverFlatAreas property is \"True,\"the output layer
shows a network of paths that continue over flat areas; when the
property is \"False,\" the output layer shows a network of paths that
stop when a flat area is encountered. A cell is considered \"flat\" when
there is no change in elevation value between it and its eight adjacent
neighbors.

## Syntax {#p35306676 .heading2 fragmentid="5002"}

`object.SlidingOverFlatAreas`{.monospace}

## Elements {#p35306678 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFlowDirectionSlide](mfflowdirectionslide.htm "MFFlowDirectionSlide Object (Keigan Grid)"){#h384958
.jumptemplate target="_self"} object.

## DataType {#p35306681 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"}.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35306683 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
