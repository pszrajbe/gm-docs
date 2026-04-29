##### OutputDegrees Property (MFGrade - Keigan Grid) {#t382136 .heading5}

The OutputDegrees property specifies if the result of the slope
calculation in the Execute method is converted to degrees.

## Syntax {#p35309925 .heading2 fragmentid="5002"}

`object.OutputDegrees`{.monospace}

## Elements {#p35309927 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGrade](mfgrade.htm "MFGrade Object (Keigan Grid)"){#h384921
.jumptemplate target="_self"} object.

## DataType {#p35309930 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}, read-write

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35309932 .heading2 fragmentid="146480"}

The formula for converting output to degrees is:

![](385295.gif){#f385295 .embeddedgiffiletemplate height="23"
width="173" vspace="0" hspace="0" align="bottom" border="0"}

Where:

s is the result of the Grade calculation

The default value is False which means that the result will not be
converted into degrees.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
