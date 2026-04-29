##### SuperPrecision Property (MFSuperSpread - Keigan Grid) {#t382546 .heading5}

The Precision property specifies the precision of the results of the
SuperSpread operation. When Precision has value \"1\" the distances or
costs are [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} integer values. When the value
of Precision is a decimal fraction such as 0.1 or 0.0001, the distances
or costs are [![](arrowright.gif){#i389144 .expandicon
border="0"}Single](javascript:toggleBlock('389144') "Single"){#h389144
.expandingblocktemplate target="_self"} floating point numbers with the
indicated number of decimal places.

::: {#d389144 .expandingblock style="display:none"}
Single precision floating-point variables are stored as IEEE 4-byte
numbers. Values can range from -3.402823E38 to -1.401298E-45 for
negative values and from 1.401298E-45 to 3.402823E38 for positive
values.
:::

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

Any integer value greater than 1 or any decimal value that is not a
multiple of 1 will result in an error.

## Syntax {#p35432192 .heading2 fragmentid="5002"}

`object.Precision`{.monospace}

## Elements {#p35432194 .heading2 fragmentid="321635"}

*object*

Required. The
[MFSuperSpread](mfsuperspread.htm "MFSuperSpread Object (Keigan Grid)"){#h384938
.jumptemplate target="_self"} object.

## DataType {#p35432197 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}.

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35432199 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
