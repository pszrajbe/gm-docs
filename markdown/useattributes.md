##### UseAttributes Property (MFCalculatorView - Keigan Grid) {#t381072 .heading5}

When the UseAttributes property is \"True,\" a combo box displaying a
list of attributes associated with a raster map is turned on. Attributes
can then be used in building a map calculator expression, and the
attribute values used in evaluating the expression. When the property is
\"False,\" the combo box is hidden.

This is typically relevant when a raster layer is created by rasterizing
a vector layer feature class. In this case, cell values act as pointers
to a table of attribute values.

## Syntax {#p35157476 .heading2 fragmentid="5002"}

`object.UseAttributes`{.monospace}

## Elements {#p35157478 .heading2 fragmentid="321635"}

*object*

Required. The
[MFCalculatorView](mfcalculatorview.htm "MFCalculatorView Object (Keigan Grid)"){#h383633
.jumptemplate target="_self"} object.

## DataType {#p35157481 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35157483 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
