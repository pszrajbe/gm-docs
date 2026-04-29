##### Move Method (MFGraphicLayer - Keigan Grid) {#t381759 .heading5}

The Move method moves the graphic object specified by the *index*
parameter to a new position in the stacking order, specified by the
*afterindex* parameter.

## Syntax {#p35253255 .heading2 fragmentid="5002"}

`object.Move(index,afterindex)`{.monospace}

## Elements {#p35253257 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGraphicLayer](mfgraphiclayer.htm "MFGraphicLayer Object (Keigan Grid)"){#h384667
.jumptemplate target="_self"} object

*index*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value giving the current graphic
object stacking position.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*afterindex*

Required. The [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} value indicating the position in
the graphic object stacking ordre where the current object will go after
(or under). If the graphic object is to be moved to the top of the
stacking order, the *afterindex* value should be \"0.\"

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35253264 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
