##### GetValueData Method (MFTempMap - Keigan Grid) {#t381536 .heading5}

The GetValueData method reads data values from a buffer into a specified
rectangular map area.

## Syntax {#p35244685 .heading2 fragmentid="5002"}

`object.GetValueData(buffer,SubRect,Type)`{.monospace}

## Elements {#p35244687 .heading2 fragmentid="321635"}

*object*

Required. The
[MFTempMap](mftempmap.htm "MFTempMap Object (Keigan Grid)"){#h383710
.jumptemplate target="_self"} object

*buffer*

A [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value defining the size of the
array holding the data values.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*SubRect*

The
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object defining the dimensions and
position of the map area associated with the data. Default is the map
bounds.

*Type*

An
[MFStreamType](mfstreamtype.htm "MFStreamType Enumeration (Keigan Grid)"){#h383809
.jumptemplate target="_self"} value defining the type of data. Default
is mfNativeStream.

## Remarks {#p35244696 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
