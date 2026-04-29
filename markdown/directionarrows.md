##### DirectionArrows Property (MFRasterLayer - Keigan Grid) {#t381824 .heading5}

The DirectionArrows property is relevant when used with a flow direction
map, such as that produced by the
[MFFlowDirection](mfflowdirection.htm "MFFlowDirection Object (Keigan Grid)"){#h384816
.jumptemplate target="_self"} operation. In a flow direction map, the
value of each cell represents the direction that run-off would flow
across the terrain represented by the cell. When the DirectionArrows
property is \"True,\"arrows showing flow direction are visible.

## Syntax {#p35259066 .heading2 fragmentid="5002"}

`object.DirectionArrows`{.monospace}

## Elements {#p35259068 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRasterLayer](mfrasterlayer.htm "MFRasterLayer Object (Keigan Grid)"){#h384669
.jumptemplate target="_self"} object.

## DataType {#p35259071 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382974 .expandicon
border="0"}Boolean](javascript:toggleBlock('382974') "Boolean"){#h382974
.expandingblocktemplate target="_self"}.

::: {#d382974 .expandingblock style="display:none"}
Boolean variables are either True or False.  They are stored as 2-byte
numbers.  When numeric types are converted to Boolean values, 0 becomes
False and all other values become True.  When Boolean values are
converted to other data types, False becomes 0 and True becomes -1.
:::

## Remarks {#p35259073 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
