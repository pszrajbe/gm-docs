##### GroupBy Method (MFLegendEntryList - Keigan Grid) {#t381275 .heading5}

The GroupBy method defines a range of legend entries as a group, based
on a specified grouping rule.

## Syntax {#p35208464 .heading2 fragmentid="5002"}

`object.GroupBy(FromIndex,ToIndex,GroupByMethod)`{.monospace}

## Elements {#p35208466 .heading2 fragmentid="321635"}

*object*

Required. The
[MFLegendEntryList](mflegendentrylist.htm "MFLegendEntryList Object (Keigan Grid)"){#h383693
.jumptemplate target="_self"} object.

*FromIndex*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} index specifying the first
legend entry of the range of legend entries defined as a group.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*ToIndex*

Required. The [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} index specifying the last legend
entry of the range of legend entries defined as a group.

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*GroupByMethod*

Required. The
[MFGrouper](mfgrouper.htm "MFGrouper Object (Keigan Grid)"){#h383687
.jumptemplate target="_self"} object specifying the grouping method
used.

## Remarks {#p35208475 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
