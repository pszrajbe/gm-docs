##### Entries Property (MFLegend - Keigan Grid) {#t381317 .heading5}

The Entries property defines the collection of
[MFLegendEntry](mflegendentry.htm "MFLegendEntry Object (Keigan Grid)"){#h383692
.jumptemplate target="_self"} objects associated with the map legend
defined by the
[MFLegend](mflegend.htm "MFLegend Object (Keigan Grid)"){#h383689
.jumptemplate target="_self"} object. A legend entry may represent a
single [![](arrowright.gif){#i389242 .expandicon border="0"}map
zone](javascript:toggleBlock('389242') "Map Zone"){#h389242
.expandingblocktemplate target="_self"} or a grouping of zones. The
[Zones](zones.htm "Zones Property (MFLegend - Keigan Grid)"){#h384056
.jumptemplate target="_self"} property defines all of the map zones
making up the raster map, while the
[Groups](groups_kg_mfenginelib_mflegendobject_p.htm "Groups Property (MFLegend - Keigan Grid)"){#h384048
.jumptemplate target="_self"} property defines any groupings of map
zones. The combination of these two lists produces the list of entries
that make up the legend.

::: {#d389242 .expandingblock style="display:none"}
A map zone is the set of all cells in a map having the same data value.
:::

## Syntax {#p35213632 .heading2 fragmentid="5002"}

`object.Entries`{.monospace}

## Elements {#p35213634 .heading2 fragmentid="321635"}

*object*

Required. The
[MFLegend](mflegend.htm "MFLegend Object (Keigan Grid)"){#h383689_2
.jumptemplate target="_self"} object.

## DataType {#p35213637 .heading2 fragmentid="417352"}

[MFLegendEntryList](mflegendentrylist.htm "MFLegendEntryList Object (Keigan Grid)"){#h383693
.jumptemplate target="_self"} (read-only).

## Remarks {#p35213639 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
