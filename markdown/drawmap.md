##### DrawMap Method (MFMap - Keigan Grid) {#t381390 .heading5}

The DrawMap method paints the map to the specified rectangle, at the
specified cell size, on the given device context.

## Syntax {#p35218048 .heading2 fragmentid="5002"}

`object.DrawMap(hDC,CellSize,Rect)`{.monospace}

## Elements {#p35218050 .heading2 fragmentid="321635"}

*object*

Required. The [MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954
.jumptemplate target="_self"} object.

*hDC*

Required. A [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value giving the device control
handle.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*CellSize*

Required. An [![](arrowright.gif){#i388363 .expandicon
border="0"}Integer](javascript:toggleBlock('388363') "Integer"){#h388363
.expandingblocktemplate target="_self"} value giving cell display size.

::: {#d388363 .expandingblock style="display:none"}
Integers are stored as 16-bit (2-byte) numbers ranging in value from
-32,768 to 32,767.
:::

*Rect*

Required. An
[MFRectangle](mfrectangle.htm "MFRectangle Object (Keigan Grid)"){#h383707
.jumptemplate target="_self"} object defining the rectangle to which the
map will be drawn.

## Remarks {#p35218059 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
