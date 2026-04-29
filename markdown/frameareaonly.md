##### FrameAreaOnly Property (MFFence - Keigan Grid) {#t382028 .heading5}

When the FrameAreaOnly property is \"True,\" the cells making up the
polygon boundaries of the output map will have value 1, the center data
points will have the same value as in the input map, and all other cells
will have value [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}. When the FrameAreaOnly property
is \"False,\" the value of each cell making up a Thiessen polygon in the
output map will be equal to the value of the corresponding center data
cell of the input map.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35523920 .heading2 fragmentid="5002"}

`object.FrameAreaOnly`{.monospace}

## Elements {#p35523922 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFence](mffence.htm "MFFence Object (Keigan Grid)"){#h384917
.jumptemplate target="_self"} object.

## DataType {#p35523925 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35523927 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
