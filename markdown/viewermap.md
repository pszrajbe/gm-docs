##### ViewerMap Property (MFRadiate - Keigan Grid) {#t382339 .heading5}

The ViewerMap property specifies the input map of viewing locations,
such as highways, scenic view stops, or residential areas. Any cell with
a non- [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"} value is considered to be a
viewing point. The layer referenced by the ViewerMap property must have
the same origin, cell resolution, orientation, and coverage as the
layers referenced by the
[SourceMap](sourcemap_kg_operationlibs_mfradiateobject_p.htm "SourceMap Property (MFRadiate - Keigan Grid)"){#h385600
.jumptemplate target="_self"} and
[ObstructionMap](obstructionmap.htm "ObstructionMap Property (MFRadiate - Keigan Grid)"){#h385601
.jumptemplate target="_self"} properties.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35335715 .heading2 fragmentid="5002"}

`object.ViewerMap`{.monospace}

## Elements {#p35335717 .heading2 fragmentid="321635"}

*object*

Required. The
[MFRadiate](mfradiate.htm "MFRadiate Object (Keigan Grid)"){#h384933
.jumptemplate target="_self"} object.

## DataType {#p35335720 .heading2 fragmentid="417352"}

[MFMap](mfmap.htm "MFMap Object (Keigan Grid)"){#h382954 .jumptemplate
target="_self"} (read-only).

## Remarks {#p35335722 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
