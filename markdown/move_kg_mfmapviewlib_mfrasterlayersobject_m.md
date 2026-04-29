##### Move Method (MFRasterLayers - Keigan Grid) {#t381841 .heading5}

The Move method changes the specified raster layer\'s position in the
layer stacking order.

## Syntax {#p35259633 .heading2 fragmentid="5002"}

`object.Move(index,afterindex)`{.monospace}

## Elements {#p35259635 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRasterLayers](mfrasterlayers.htm "MFRasterLayers Object (Keigan Grid)"){#h384670
.jumptemplate target="_self"} object

*index*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value giving the current raster
layer stacking position.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*afterindex*

Required. The [![](arrowright.gif){#i388223_2 .expandicon
border="0"}Long](javascript:toggleBlock('388223_2') "Long"){#h388223_2
.expandingblocktemplate target="_self"} value specifying the raster
layer the current layer will go after (or under.) If the raster layer is
to be moved to the top of the stacking order, the *afterindex* value
should be \"0.\"

::: {#d388223_2 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35259642 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
