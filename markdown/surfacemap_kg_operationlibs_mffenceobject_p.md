##### SurfaceMap Property (MFFence - Keigan Grid) {#t382031 .heading5}

The SurfaceMap property identifies the input map. Typically, the input
map is made up of individual, sparse data cells, each cell having a
unique value and all other cells having the value
[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35524229 .heading2 fragmentid="5002"}

`object.SurfaceMap`{.monospace}

## Elements {#p35524231 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFence](mffence.htm "MFFence Object (Keigan Grid)"){#h384917
.jumptemplate target="_self"} object.

## DataType {#p35524234 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35524236 .heading2 fragmentid="146480"}

Normally the property SurfaceMap is reserved for a specific type of grid
layer that represents a continuous surface such as a DEM. For this
object, consider this property to mean the same as a SourceMap.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
