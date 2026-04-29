##### SourceMap Property (MFFindWatersheds - Keigan Grid) {#t382096 .heading5}

The Source property identifies the input map of ambiguous flow cells,
such as that produced by the
[MFFindAmbiguousFlow](mffindambiguousflow.htm "MFFindAmbiguousFlow Object (Keigan Grid)"){#h384955
.jumptemplate target="_self"} object. Each
non-[![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} cell represents a cell that
meets at least one of the ambiguous flow conditions: (1) the cell
contributes flow out to more than one adjacent cell; (2) the cell does
not contribute flow out to any other cell; or, (3) the cell both
contributes flow to, and receives flow from, the same adjacent cell.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35304619 .heading2 fragmentid="5002"}

`object.SourceMap`{.monospace}

## Elements {#p35304621 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFindWatersheds](mffindambiguousflow.htm "MFFindAmbiguousFlow Object (Keigan Grid)"){#h384955_2
.jumptemplate target="_self"} object.

## DataType {#p35304624 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"}.

## Remarks {#p35304626 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
