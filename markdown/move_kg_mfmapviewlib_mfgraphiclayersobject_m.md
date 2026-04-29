##### Move Method (MFGraphicLayers - Keigan Grid) {#t381779 .heading5}

The Move method changes the specified graphic layer\'s position in the
layer stacking order, from that identified by the *index* parameter, to
that following the position specified by the *afterindex* parameter..

## Syntax {#p35255127 .heading2 fragmentid="5002"}

`object.Move(index,afterindex)`{.monospace}

## Elements {#p35255129 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGraphicLayers](mfgraphiclayers.htm "MFGraphicLayers Object (Keigan Grid)"){#h384668
.jumptemplate target="_self"} object

*index*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value giving the current graphic
layer stacking position.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*afterindex*

Required. The [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} value specifying the graphic
layer the current layer will go after (or under.) If the graphic layer
is to be moved to the top of the stacking order, the *afterindex* value
should be \"0.\"

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35255136 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
