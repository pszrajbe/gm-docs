##### GetLineIsVoid Method (MFCells - Keigan Grid) {#t381143 .heading5}

The GetLineIsVoid method returns an array of
[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} values that identify the cells
making up a line as either [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} or not Void.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Syntax {#p35174937 .heading2 fragmentid="5002"}

`object.GetLineIsVoid(RowStart,ColumnStart,RowEnd,ColumnEnd)`{.monospace}

## Elements {#p35174939 .heading2 fragmentid="321635"}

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

## Remarks {#p35174950 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
