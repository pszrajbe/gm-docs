##### ResultMap Property (MFFindAmbiguousFlow - Keigan Grid) {#t382066 .heading5}

The ResultMap property defines the output map of cells of ambiguous
flow. All cells in the output layer have data value equal to either zero
or [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}. Cells with value Void are those
with non-ambiguous flow. Cells with value 0 are those with ambiguous
flow, and meet at least one of two conditions: (1) the cell contributes
flow out to more than one adjacent cell; or, (2) the cell both
contributes and receives flow from the same adjacent cell.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35304221 .heading2 fragmentid="5002"}

`object.ResultMap`{.monospace}

## Elements {#p35304223 .heading2 fragmentid="321635"}

*object*

Required. The
[MFFindAmbiguousFlow](mffindambiguousflow.htm "MFFindAmbiguousFlow Object (Keigan Grid)"){#h384955
.jumptemplate target="_self"} object.

## DataType {#p35304226 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35304228 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
