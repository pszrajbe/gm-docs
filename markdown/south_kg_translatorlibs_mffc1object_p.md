##### South Property (MFFc1 - Keigan Grid) {#t382753 .heading5}

The South property specifies the southern extent of the map data to be
imported. The South property in conjunction with the
[East](east_kg_translatorlibs_mffc1object_p.htm "East Property (MFFc1 - Keigan Grid)"){#h386209
.jumptemplate target="_self"},
[West](west_kg_translatorlibs_mffc1object_p.htm "West Property (MFFc1 - Keigan Grid)"){#h386219
.jumptemplate target="_self"}, and
[North](north_kg_translatorlibs_mffc1object_p.htm "North Property (MFFc1 - Keigan Grid)"){#h386213
.jumptemplate target="_self"} properties can be used to specify the
entire map or a subscene of the map for import. The
[East](east_kg_translatorlibs_mffc1object_p.htm "East Property (MFFc1 - Keigan Grid)"){#h386209_2
.jumptemplate target="_self"} and
[North](north_kg_translatorlibs_mffc1object_p.htm "North Property (MFFc1 - Keigan Grid)"){#h386213_2
.jumptemplate target="_self"} properties function as offsets, with the
specified value being subtracted from incoming coordinate values. These
offsets, along with the
[GridSize](gridsize_kg_translatorlibs_mffc1object_p.htm "GridSize Property (MFFc1 - Keigan Grid)"){#h386211
.jumptemplate target="_self"} property, define the row/column coordinate
system of the imported layers.

## Syntax {#p35394364 .heading2 fragmentid="5002"}

`object.South`{.monospace}

## Elements {#p35394366 .heading2 fragmentid="321635"}

*object*

Required. The [M FFc1](mffc1.htm "MFFc1 Object (Keigan Grid)"){#h385988
.jumptemplate target="_self"} object.

## DataType {#p35394369 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35394371 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
