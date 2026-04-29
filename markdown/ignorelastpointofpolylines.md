##### IgnoreLastPointofPolylines Property (MFDxf - Keigan Grid) {#t382718 .heading5}

When the IgnoreLastPointofPolylines property is \"True,\" the last point
of polyline objects in the input (.dxf) file will be ignored. This is
necessary when the first point of the object is erroneously repeated at
the end of the point list.

## Syntax {#p35384678 .heading2 fragmentid="5002"}

`object.IgnoreLastPointofPolylines`{.monospace}

## Elements {#p35384680 .heading2 fragmentid="321635"}

*object*

Required. The [MFDxf](mfdxf.htm "MFDxf Object (Keigan Grid)"){#h385987
.jumptemplate target="_self"} object.

## DataType {#p35384683 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35384685 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
