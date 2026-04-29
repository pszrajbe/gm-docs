##### CellData Property (MFCells - Keigan Grid) {#t381155 .heading5}

The CellData property allows the user to access the data value of the
specified cell as an MFValue value.

## Syntax {#p35175226 .heading2 fragmentid="5002"}

`object.CellData(Row,Column)`{.monospace}

## Elements {#p35175228 .heading2 fragmentid="321635"}

*object*

Required. The
[MFCells](mfcells.htm "MFCells Object (Keigan Grid)"){#h383683
.jumptemplate target="_self"} object.

*Row*

Required. [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"}. The row coordinate of the cell.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*Column*

Required. [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"}. The column coordinate of the
cell.

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## DataType {#p35175235 .heading2 fragmentid="417352"}

MFValue. All map data values are stored internally as this type.

## Remarks {#p35175237 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
