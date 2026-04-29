##### ChangeValue Method (MFLegendEntryList - Keigan Grid) {#t381273 .heading5}

The ChangeValue method applies a new value to a legend entry or adds a
constant value to each value in a range of legend entries.

## Syntax {#p35208439 .heading2 fragmentid="5002"}

`object.ChangeValue(FromIndex,ToIndex,newValue)`{.monospace}

## Elements {#p35208441 .heading2 fragmentid="321635"}

*object*

Required. The
[MFLegendEntryList](mflegendentrylist.htm "MFLegendEntryList Object (Keigan Grid)"){#h383693
.jumptemplate target="_self"} object.

*FromIndex*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} index specifying the first
legend entry of the range of legend entries to which the new value will
be applied.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*ToIndex*

Required. The [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} index specifying the last legend
entry of the range of legend entries to which the new value will be
applied.

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*newValue*

Required. The
[MFCell](mfcell.htm "MFCell Object (Keigan Grid)"){#h382953
.jumptemplate target="_self"} object defining the value to be applied to
the legend entry or range of legend entries.

## Remarks {#p35208451 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
