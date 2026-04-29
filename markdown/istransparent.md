##### IsTransparent Property (MFColor - Keigan Grid) {#t381176 .heading5}

When the IsTransparent property is \"True,\" the color defined by the
[MFColor](mfcolor.htm "MFColor Object (Keigan Grid)"){#h383675
.jumptemplate target="_self"} object is \"transparent.\" That is, when a
raster map layer with \"transparent\"cells is used in overlay
operations, the cells \"beneath\" the transparent cells are visible.

## Syntax {#p35199102 .heading2 fragmentid="5002"}

`object.IsTransparent`{.monospace}

## Elements {#p35199104 .heading2 fragmentid="321635"}

*object*

Required. The
[MFColor](mfcolor.htm "MFColor Object (Keigan Grid)"){#h383675_2
.jumptemplate target="_self"} object.

## DataType {#p35199107 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} (read-only).

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35199109 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
