##### ResultMap Property (MFFence - Keigan Grid) {#t382030 .heading5}

The ResultMap property defines the output map of Thiessen polygons
constructed around the cells corresponding to the
non-[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} data points of the input map.
When the FrameAreaOnly property is \"False,\" the cells making up the
polygons have the value of the center cell of the input map. When the
FrameAreaOnly property is \"True\" the cell values of the output map are
such that the boundaries of the Thiessen polygons have value \"1,\" the
center data cells have the same value they had in the input map, and all
other cells have value Void.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35523979 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35523981 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFence](mffence.htm "MFFence Object (Keigan Grid)"){#h384917
.jumptemplate target="_self"} object.

## DataType {#p35523984 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35523986 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
