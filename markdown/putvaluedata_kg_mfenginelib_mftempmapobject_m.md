##### PutValueData Method (MFTempMap - Keigan Grid) {#t381537 .heading5}

The PutValueData method enters an array of values into a rectangular map
area.

## Syntax {#p35244726 .heading2 fragmentid="5002"}

`object.PutValueData(buffer,SubRect)`{.monospace}

## Elements {#p35244728 .heading2 fragmentid="321635"}

*object*

Required. The
[MFTempMap](mftempmap.htm "MFTempMap Object (Keigan Grid)"){#h383710
.jumptemplate target="_self"} object.

*buffer*

Required. A [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value defining the array holding
the data values.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*SubRect*

The
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object defining the map area associated
with the data values. The default case is a rectangular area equal to
the map bounds.

## Remarks {#p35244735 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
