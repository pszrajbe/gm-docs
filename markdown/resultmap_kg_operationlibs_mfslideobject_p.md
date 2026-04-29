##### ResultMap Property (MFSlide - Keigan Grid) {#t382477 .heading5}

The ResultMap property defines the output map of steepest paths. It has
the same origin, orientation, cell resolution and coverage as the input
map. The cell values of the output layer define the possible paths from
each cell. From each cell, the adjacent cells are assigned values as
shown below. The value assigned to the cell is the sum of the values of
all adjacent cells that fit the definition of \"steepest path.\" For
example, if the paths into the cells designated as \"32,\" \"64,\" and
\"128\" all fit the defnition of \"steepest path,\" the value of the
cell would be 32 + 64 + 128 = 224.

![](385817.gif){#f385817 .embeddedgiffiletemplate height="165"
width="189" vspace="0" hspace="0" align="bottom" border="0"}

## Syntax {#p35351176 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35351178 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSlide](mfslide.htm "MFSlide Object (Keigan Grid)"){#h384935
.jumptemplate target="_self"} object.

## DataType {#p35351181 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35351183 .heading2 fragmentid="146480"}

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
