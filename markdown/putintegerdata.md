##### PutIntegerData Method (MFCells - Keigan Grid) {#t381145 .heading5}

The PutIntegerData method puts integer data values stored in a buffer
into a specified rectangular map area.

## Syntax {#p35174965 .heading2 fragmentid="5002"}

`object.PutIntegerData(buffer,SubRect,Offset)`{.monospace}

## Elements {#p35174967 .heading2 fragmentid="321635"}

**object**

Required. The
[MFCells](mfcells.htm "MFCells Object (Keigan Grid)"){#h383683
.jumptemplate target="_self"} object.

**buffer**

Required. A [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value defining the array of data
values.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

**SubRect**

The
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object defining the map area associated
with the data values. Defaults to the entrie map bounds.

**Offset**

A [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} value specifying where in the
subrectangle the data sequence is to start. Defaults to 0.

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35174977 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
