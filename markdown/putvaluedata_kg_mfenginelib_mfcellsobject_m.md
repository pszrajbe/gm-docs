##### PutValueData Method (MFCells - Keigan Grid) {#t381149 .heading5}

The PutValueData method enters an array of values into a rectangular map
area.

## Syntax {#p35175135 .heading2 fragmentid="5002"}

`object.PutValueData(buffer,SubRect)`{.monospace}

## Elements {#p35175137 .heading2 fragmentid="321635"}

*object*

Required. The
[MFCells](mfcells.htm "MFCells Object (Keigan Grid)"){#h383683
.jumptemplate target="_self"} object.

*buffer*

required. A [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value defining the array of data
values.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*SubRect*

The
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object defining the map area associated
with the data values.

## Remarks {#p35175144 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
