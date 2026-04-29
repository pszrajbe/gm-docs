##### UseValueAsKey Property (MFRasterToVector - Keigan Grid) {#t382804 .heading5}

The UseValueAsKey property is relevant only when the map involved
represents point data, with each point having a unique data value
associated with it. When the property is \"True,\" the data values are
used as database key values. If the property is \"True,\" but the point
values are not unique, an error results.

## Syntax {#p35396665 .heading2 fragmentid="5002"}

`object.UseValueAsKey`{.monospace}

## Elements {#p35396667 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRasterToVector](mfrastertovector.htm "RasterToVector Object (Keigan Grid)"){#h385991
.jumptemplate target="_self"} object.

## DataType {#p35396670 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35396672 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
