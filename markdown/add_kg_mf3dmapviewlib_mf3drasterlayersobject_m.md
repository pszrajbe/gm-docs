##### Add Method (MF3DRasterLayers - Keigan Grid) {#t381026 .heading5}

The Add method creates an
[MF3DRasterLayer](mf3drasterlayer.htm "MF3DRasterLayer Object (Keigan Grid)"){#h383520
.jumptemplate target="_self"} object and adds it to the collection of
raster map layers associated with a 3D map view. The layer\'s position
in the stacking order is specified by the *afterindex* parameter.

## Syntax {#p35139339 .heading2 fragmentid="5002"}

`object.Add(afterindex)`{.monospace}

## Elements {#p35139341 .heading2 fragmentid="321635"}

*object*

Required. The
[MF3DRasterLayers](mf3drasterlayers.htm "MF3DRasterLayers Object (Keigan Grid)"){#h383521
.jumptemplate target="_self"} object.

*afterindex*

Required. A [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} value specifying which raster
layer the new raster layer will be after (or under) in the stacking
order. If the new raster layer is to be at the top of the stack, the
*afterindex* parameter should be \"0.\"

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## Remarks {#p35139346 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
