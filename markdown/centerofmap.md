##### CenterOfMap Property (MFRotate - Keigan Grid) {#t382394 .heading5}

When the CenterOfMap property is \"True,\" the input map is rotated
around the geometric center of the map. When the Centreof Map property
is \"False,\"the input map is rotated around the point defined by the
[AroundRow](aroundrow.htm "AroundRow Property (MFRotate - Keigan Grid)"){#h385691
.jumptemplate target="_self"} and
[AroundColumn](aroundcolumn.htm "AroundColumn Property (MFRotate - Keigan Grid)"){#h385690
.jumptemplate target="_self"} properties, both of which must be defined.
When the CenterOfMap property is \"True,\" the
[AroundRow](aroundrow.htm "AroundRow Property (MFRotate - Keigan Grid)"){#h385691_2
.jumptemplate target="_self"} and
[AroundColumn](aroundcolumn.htm "AroundColumn Property (MFRotate - Keigan Grid)"){#h385690_2
.jumptemplate target="_self"} properties are ignored.

## Syntax {#p35346241 .heading2 fragmentid="5002"}

`object.CenterOfMap`{.monospace}

## Elements {#p35346243 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRotate](mfrotate.htm "MFRotate Object (Keigan Grid)"){#h384952
.jumptemplate target="_self"} object.

## DataType {#p35346246 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}*.*

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35346248 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
