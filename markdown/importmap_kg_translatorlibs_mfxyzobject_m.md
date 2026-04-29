##### ImportMap Method (MFXyz - Keigan Grid) {#t382895 .heading5}

The ImportMap method translates the data file named by the
[FileName](filename_kg_translatorlibs_mfxyzobject_p.htm "FileName Property (MFXyz - Keigan Grid)"){#h386436
.jumptemplate target="_self"} property into .mfm format, using the
information provided by the properties of the
[MFXyz](mfxyz.htm "MFXyz Object (Keigan Grid)"){#h385997 .jumptemplate
target="_self"} object.

Any cell that is not identified by an X/Y/Z triple in the .xyz file will
have value [![](arrowright.gif){#i388396 .expandicon
border="0"}Void](javascript:toggleBlock('388396') "Void"){#h388396
.expandingblocktemplate target="_self"}.

::: {#d388396 .expandingblock style="display:none"}
Void is a special map data value indicating the absence of data.
:::

## Syntax {#p35534534 .heading2 fragmentid="5002"}

`object.ImportMap`{.monospace}

## Elements {#p35534536 .heading2 fragmentid="321635"}

*object*

Required. The [MFXyz](mfxyz.htm "MFXyz Object (Keigan Grid)"){#h385997_2
.jumptemplate target="_self"} object .

## Remarks {#p35534539 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
