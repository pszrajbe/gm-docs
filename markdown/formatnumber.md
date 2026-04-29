##### FormatNumber Property (MFNumberFormat - Keigan Grid) {#t381439 .heading5}

The FormatNumber property takes as input a single value or the upper and
lower limits of a value range and returns a formatted string used to
display the value or value range in the legend.

## Syntax {#p35219834 .heading2 fragmentid="5002"}

`object.FormatNumber(val1,val2)`{.monospace}

## Elements {#p35219836 .heading2 fragmentid="321635"}

*object*

Required. The
[MFNumberFormat](mfnumberformat.htm "MFNumberFormat Object (Keigan Grid)"){#h383702
.jumptemplate target="_self"} object.

*val1*

Required. The
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object defining the input value. Can be
either a single value or the lower limit of a value range.

*val2*

Required. The
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953_2
.jumptemplate target="_self"} object defining the upper limit of a value
range.

## DataType {#p35219843 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382963 .expandicon
border="0"}String](javascript:toggleBlock('382963') "String"){#h382963
.expandingblocktemplate target="_self"} (read-only).

::: {#d382963 .expandingblock style="display:none"}
Fixed-length String variables have storage size equal to the size of the
string.  The codes for String variables range from 0 to 255.
:::

## Remarks {#p35219845 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
