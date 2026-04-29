##### GetValueData Method (MFCells - Keigan Grid) {#t381144 .heading5}

The GetValueData method reads data values from a specified rectangular
map area into a buffer.

## Syntax {#p35174952 .heading2 fragmentid="5002"}

`object.GetValueData(buffer,SubRect,Type)`{.monospace}

## Elements {#p35174954 .heading2 fragmentid="321635"}

*object*

Required. The
[MFCells](mfcells.htm "MFCells Object (Keigan Grid)"){#h383683
.jumptemplate target="_self"} object.

*buffer*

Required. A [![](arrowright.gif){#i388223 .expandicon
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
.jumptemplate target="_self"} object defining the dimensions and
position of the map area associated with the data. Defaults to the
entire map bounds.

*Type*

An
[MFStreamType](mfstreamtype.htm "MFStreamType Enumeration (Keigan Grid)"){#h383809
.jumptemplate target="_self"} value defining the type of data. Defaults
to mfNative Stream.

## Remarks {#p35174963 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
