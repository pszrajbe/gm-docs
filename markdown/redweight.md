##### RedWeight Property (MFMerge - Keigan Grid) {#t382280 .heading5}

The RedWeight property gives a weighting factor, expressed as a percent,
that is applied to the data values of the map specified by the
RedSourceMap property. Values greater than 100 will increase or stretch
the contrast and values less than 100 will decrease or compress the
contrast. The default value of the RedWeight property is zero; if the
RedSourceMap property is defined and a non-zero value has not been given
to the RedWeight property, an error message will result.

## Syntax {#p35331184 .heading2 fragmentid="5002"}

`object.RedWeight`{.monospace}

## Elements {#p35331186 .heading2 fragmentid="321635"}

*object*

Required. The
[MFMerge](mfmerge.htm "MFMerge Object (Keigan Grid)"){#h384913
.jumptemplate target="_self"} object.

## DataType {#p35331189 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i389144 .expandicon
border="0"}Single](javascript:toggleBlock('389144') "Single"){#h389144
.expandingblocktemplate target="_self"}

::: {#d389144 .expandingblock style="display:none"}
Single precision floating-point variables are stored as IEEE 4-byte
numbers. Values can range from -3.402823E38 to -1.401298E-45 for
negative values and from 1.401298E-45 to 3.402823E38 for positive
values.
:::

## Remarks {#p35331191 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
