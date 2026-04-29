##### Add Method (MFGraphicLayer - Keigan Grid) {#t381753 .heading5}

The Add method adds an
[MFGraphic](mfgraphic.htm "MFGraphic Object (Keigan Grid)"){#h384479
.jumptemplate target="_self"} object to the graphic map layer and
assigns it a place in the object stacking order.

## Syntax {#p35252811 .heading2 fragmentid="5002"}

`object.Add(Graphic,afterindex)`{.monospace}

## Elements {#p35252813 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGraphicLayer](mfgraphiclayer.htm "MFGraphicLayer Object (Keigan Grid)"){#h384667
.jumptemplate target="_self"} object

*Graphic*

Required. The
[MFGraphic](mfgraphic.htm "MFGraphic Object (Keigan Grid)"){#h384479_2
.jumptemplate target="_self"} object being added to the graphic map
layer.

*afterindex*

Required. A [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value specifying which graphic
object the current graphic object will be after (or under) in the
stacking order. If the current graphic object is to be at the top of the
stack, the *afterindex* parameter should be \"0.\"

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35252820 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
