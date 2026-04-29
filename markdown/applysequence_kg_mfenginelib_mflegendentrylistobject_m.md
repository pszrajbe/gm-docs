##### ApplySequence Method (MFLegendEntryList - Keigan Grid) {#t381271 .heading5}

The ApplySequence method applies a color sequence to a range of legend
entries.

## Syntax {#p35208277 .heading2 fragmentid="5002"}

`object.ApplySequence(FromIndex,ToIndex,Sequence)`{.monospace}

## Elements {#p35208279 .heading2 fragmentid="321635"}

*object*

Required. The MFLegendEntryList object.

*FromIndex*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} index specifying the first
legend entry of the range of legend entries to which the color sequence
will be applied.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*ToIndex*

Required. The [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} index specifying the last legend
entry of the range of legend entries to which the color sequence will be
applied.

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*Sequence*

Required. The
[MFColorSequence](mfcolorsequence.htm "MFColorSequence Object (Keigan Grid)"){#h383684
.jumptemplate target="_self"} object defining the color sequence to be
applied to the range of legend entries.

## Remarks {#p35208289 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
