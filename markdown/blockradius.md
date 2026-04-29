##### BlockRadius Property (MFSpline - Keigan Grid) {#t382486 .heading5}

The BlockRadiu**s** property defines the size of a square block within
which one spline calculation is shared. A spline surface is calculated
around the center cell of the block, and used to assign data values to
all VOID cells within the block. The length of side of the block
(measured in cells) is equal to twice the BlockRadius value, plus 1. For
example, a BlockRadius value of 2 defines a 5 cell by 5 cell block.

## Syntax {#p35351382 .heading2 fragmentid="5002"}

`object.BlockRadius`{.monospace}

## Elements {#p35351384 .heading2 fragmentid="321635"}

**object**

Required. The
[MFSpline](mfspline.htm "MFSpline Object (Keigan Grid)"){#h384936
.jumptemplate target="_self"} object.

**object.**

## DataType {#p35351388 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"}.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35351390 .heading2 fragmentid="146480"}

 

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
