##### InRange Method (MFRange - Keigan Grid) {#t381484 .heading5}

The InRange method returns a [![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"} value indicating whether the
specified value falls within the range of map values defined by the
[MFRange](mfrange.htm "MFRange Object (Keigan Grid)"){#h383705
.jumptemplate target="_self"} object. A \"True\" value indicates that
the specified value is within the range.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Syntax {#p35239672 .heading2 fragmentid="5002"}

`object.InRange(Value)`{.monospace}

## Elements {#p35239674 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRange](mfrange.htm "MFRange Object (Keigan Grid)"){#h383705_2
.jumptemplate target="_self"} object.

*Value*

Required. The
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object defining the value that is being
tested against the range.

## Remarks {#p35239679 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
