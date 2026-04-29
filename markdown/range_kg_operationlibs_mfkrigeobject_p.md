##### Range Property (MFKrige) {#t382251 .heading5}

# Range Property (MFKrige - Keigan Grid) {#p35320856 .heading1 fragmentid="1348785"}

The Range property defines the interpolation neighborhood around the
target cell (a cell with value [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} for which a data value is
estimated). When the Range property is set to \"n,\"all non-Void data
values of cells within n rows or columns of the target cell are used to
estimate the new data value. If the Range value is not specified, all
non-Void data values in the map are used.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35320858 .heading2 fragmentid="5002"}

`object.Range`{.monospace}

## Elements {#p35320860 .heading2 fragmentid="321635"}

*object*

Required. The
[MFKrige](mfkrige.htm "MFKrige Object (Keigan Grid)"){#h384929
.jumptemplate target="_self"} object.

## DataType {#p35320863 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35320865 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
