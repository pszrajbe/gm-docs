##### West Property (MFMif - Keigan Grid) {#t382789 .heading5}

The West property specifies the western extent of the map data to be
imported. The West property in conjunction with the
[East](east_kg_translatorlibs_mfmifobject_p.htm "East Property (MFMif - Keigan Grid)"){#h386260
.jumptemplate target="_self"},
[North](north_kg_translatorlibs_mfmifobject_p.htm "North Property (MFMif - Keigan Grid)"){#h386266
.jumptemplate target="_self"}, and
[South](south_kg_translatorlibs_mfmifobject_p.htm "South Property (MFMif - Keigan Grid)"){#h386270
.jumptemplate target="_self"} properties can be used to specify the
entire map or a subscene of the map for import. The
[East](east_kg_translatorlibs_mfmifobject_p.htm "East Property (MFMif - Keigan Grid)"){#h386260_2
.jumptemplate target="_self"} and
[North](%22North_KG_TranslatorLibs_MFMifObject_P.htm ""North_KG_TranslatorLibs_MFMifObject_P.htm"){.jumptemplate
target="_self"} properties function as offsets, with the specified value
being subtracted from incoming coordinate values. These offsets, along
with the
[GridSize](%22%20GridSize_KG_TranslatorLibs_MFMifObject_P.htm? "" GridSize_KG_TranslatorLibs_MFMifObject_P.htm?"){.jumptemplate
target="_self"} property, define the row/column coordinate system of the
imported layers.

## Syntax {#p35395871 .heading2 fragmentid="5002"}

`object.West`{.monospace}

## Elements {#p35395873 .heading2 fragmentid="321635"}

*object*

Required. The [MFMif](mfmif.htm "MFMif Object (Keigan Grid)"){#h385990
.jumptemplate target="_self"} object.

## DataType {#p35395876 .heading2 fragmentid="417352"}

[![](arrowright.gif){#i382960 .expandicon
border="0"}Double](javascript:toggleBlock('382960') "Double"){#h382960
.expandingblocktemplate target="_self"}

::: {#d382960 .expandingblock style="display:none"}
Double precision floating-point variables are stored as IEEE 8-byte
numbers.  Values can range from -1.79769313486232E308 to
-4.94065645841247E-324 for negative values and from
4.94065645841247E-324 to 1.79769313486232E308 for positive values.
:::

## Remarks {#p35395878 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
