##### ChangeColor Method (MFLegendEntryList - Keigan Grid) {#t381272 .heading5}

The ChangeColor method applies a new color to a legend entry or range of
legend entries.

## Syntax {#p35208412 .heading2 fragmentid="5002"}

`object.ChangeColor(FromIndex,ToIndex,Color)`{.monospace}

## Elements {#p35208414 .heading2 fragmentid="321635"}

*object*

Required. The
[MFLegendEntryList](mflegendentrylist.htm "MFLegendEntryList Object (Keigan Grid)"){#h383693
.jumptemplate target="_self"} object.

*FromIndex*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} index specifying the first
legend entry of the range of legend entries to which the new color will
be applied.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*ToIndex*

Required. The [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} index specifying the last legend
entry of the range of legend entries to which the new color will be
applied.

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*Color*

Required. The
[MFColor](mfcolor.htm "MFColor Object (Keigan Grid)"){#h383675
.jumptemplate target="_self"} object defining the color to be applied to
the legend entry or range of legend entries.

## Remarks {#p35208423 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
