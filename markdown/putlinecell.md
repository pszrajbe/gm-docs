##### PutLineCell Method (MFCells - Keigan Grid) {#t381146 .heading5}

The PutLineCell method puts values defined by an array of
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} objects into the raster line defined by
the starting and ending row-column coordinates.

## Syntax {#p35174979 .heading2 fragmentid="5002"}

`object.PutLineCell(RowStart,ColumnStart,RowEnd,ColumnEnd,Values)`{.monospace}

## Elements {#p35174981 .heading2 fragmentid="321635"}

*object*

Required. The
[MFCells](mfcells.htm "MFCells Object (Keigan Grid)"){#h383683
.jumptemplate target="_self"} object.

*RowStart*

Required. A [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value defining the starting row
of the line.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*ColumnStart*

Required. A [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} value defining the starting
column of the line.

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*RowEnd*

Required. A [![](arrowright.gif){#i388223_3 .expandicon
border="0"}Long](javascript:toggleBlock('388223_3') "Long"){#h388223_3
.expandingblocktemplate target="_self"} value defining the ending row of
the line.

::: {#d388223_3 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*ColumnEnd*

Required. A [![](arrowright.gif){#i388223_4 .expandicon
border="0"}Long](javascript:toggleBlock('388223_4') "Long"){#h388223_4
.expandingblocktemplate target="_self"} value defining the ending column
of the line.

::: {#d388223_4 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*Values*

Required. The array of
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953_2
.jumptemplate target="_self"} objects being assigned to the line.

## Remarks {#p35174994 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
