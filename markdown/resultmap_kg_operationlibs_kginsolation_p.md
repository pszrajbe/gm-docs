##### ResultMap Property (KGInsolation - Keigan Grid) {#t381943 .heading5}

The ResultMap property defines the output map in which cell values give
the incident solar radiation value in Watts m\^-2 for the specified date
and time, assuming no cloud cover or shading. The maximum possible data
range is from \"0\" to \"1366.1\".

## Syntax {#p35264246 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35264248 .heading2 fragmentid="321635"}

*object*

Required. The
[KGInsolation](kginsolation.htm "KGInsolation Object (Keigan Grid)"){#h385026
.jumptemplate target="_self"} object.

## DataType {#p35264251 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35264253 .heading2 fragmentid="146480"}

For best results, apply a fixed [color
sequence](mfcolorsequence.htm "MFColorSequence Object (Keigan Grid)"){#h383684
.jumptemplate target="_self"} to the **ResultMap** so that visual
comparisons can be made from one layer to the next. 0.0W/m^2^ should
always be 100% black and 1366.1W/m^2^ should always be 100% white.
Values between these two extremes should be colored with a consistent
gray tone.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
