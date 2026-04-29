##### ZoneMap Property (MFScore - Keigan Grid) {#t382439 .heading5}

The ZoneMap property specifies the map that defines the regions for
which the summary statistics are computed. Each region is equivalent to
a [![](arrowright.gif){#i389242 .expandicon border="0"}map
zone](javascript:toggleBlock('389242') "Map Zone"){#h389242
.expandingblocktemplate target="_self"}, whether contiguous or
discontinuous. [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} cells in the zone map will
result in the corresponding cells of the output map having value Void .

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

::: {#d389242 .expandingblock style="display:none"}
A map zone is the set of all cells in a map having the same data value.
:::

Examples of regions include agricultural, landscape, geological, or
political units, postal code zones, and electoral districts.

## Syntax {#p35348208 .heading2 fragmentid="5002"}

`object.ZoneMap`{.monospace}

## Elements {#p35348210 .heading2 fragmentid="321635"}

*object*

Required. The
[MFScore](mfscore.htm "MFScore Object (Keigan Grid)"){#h384944
.jumptemplate target="_self"} object.

## DataType {#p35348213 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35348215 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
