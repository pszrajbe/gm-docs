##### VerticalOffset Property (MFSample - Keigan Grid) {#t382408 .heading5}

The VerticalOffset property gives the sampling start point as a vertical
offset, counted in rows, from the top of the map. A VerticalOffset value
of \"3\" will start sampling with the third row of the map. The value of
the VerticalOffset property must be greater than or equal to 0 and less
than the value of the
[VerticalRatio](verticalratio.htm "VerticalRatio Property (MFSample - Keigan Grid)"){#h385708
.jumptemplate target="_self"} property. If the VerticalOffset property
is not assigned a value, sampling begins with the first row of the map.

## Syntax {#p35347027 .heading2 fragmentid="5002"}

`object.VerticalOffset`{.monospace}

## Elements {#p35347029 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSample](mfsample.htm "MFSample Object (Keigan Grid)"){#h384953
.jumptemplate target="_self"} object.

## DataType {#p35347032 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"}

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35347034 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
