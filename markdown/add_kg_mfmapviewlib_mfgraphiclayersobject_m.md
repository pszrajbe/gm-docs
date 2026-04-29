##### Add Method (MFGraphicLayers - Keigan Grid) {#t381778 .heading5}

The Add method creates an
[MFGraphicLayer](mfgraphiclayer.htm "MFGraphicLayer Object (Keigan Grid)"){#h384667
.jumptemplate target="_self"} object and adds it to the collection of
graphic layers displayed in the control. The layer\'s position in the
stacking order is specified by the *afterindex* parameter.

## Syntax {#p35254954 .heading2 fragmentid="5002"}

`object.Add(afterindex)`{.monospace}

## Elements {#p35254956 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGraphicLayers](mfgraphiclayers.htm "MFGraphicLayers Object (Keigan Grid)"){#h384668
.jumptemplate target="_self"} object

*afterindex*

Required. A [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value specifying which graphic
layer the current graphic layer will be after (or under) in the stacking
order. If the current graphic layer is to be at the top of the stack,
the *afterindex* parameter should be \"0.\"

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35254961 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
