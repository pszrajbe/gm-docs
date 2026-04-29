##### Status Method (IMFProgressIndicator - Keigan Grid) {#t381110 .heading5}

The Status method provides numerical values indicating the estimated
amount of the operation that is completed, and the total amount of the
operation. These values are dependent upon the specific operation and
the conditions under which the operation is used. For example, in some
cases, *EstimatedAmountComplete* is equal to the number of raster map
rows that have been processed, and *TotalAmount* is equal to the total
number of rows in the raster map.

## Syntax {#p35163413 .heading2 fragmentid="5002"}

`object.Status(EstimatedAmountComplete,TotalAmount)`{.monospace}

## Elements {#p35163415 .heading2 fragmentid="321635"}

*object*

Required. The
[IMFProgressIndicator](imfprogressindicator.htm "IMFProgressIndicator Object (Keigan Grid)"){#h382972
.jumptemplate target="_self"} object

*EstimatedAmountComplete*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value indicating the estimated
amount of the operation or process that has been completed.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*TotalAmount*

Required. The [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} value indicating that the
operation or process has reached completion.

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35163422 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
