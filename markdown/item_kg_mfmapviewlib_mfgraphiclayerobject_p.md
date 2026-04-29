##### Item Property (MFGraphicLayer - Keigan Grid) {#t381768 .heading5}

The Item property is an index into the collection of
[MFGraphic](mfgraphic.htm "MFGraphic Object (Keigan Grid)"){#h384479
.jumptemplate target="_self"} objects. The property gives the object
stacking order, with \"1\" being on top. A graphic object in a layer can
obscure any other object(s) or portion(s) of objects that it is on top
of.

## Syntax {#p35254217 .heading2 fragmentid="5002"}

`object.Item(Index)`{.monospace}

## Elements {#p35254219 .heading2 fragmentid="321635"}

*object*

Required. The
[MFGraphicLayer](mfgraphiclayer.htm "MFGraphicLayer Object (Keigan Grid)"){#h384667
.jumptemplate target="_self"} object.

*Index*

Required. The 1-based, [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} pointer to the specific
[MFGraphic](mfgraphic.htm "MFGraphic Object (Keigan Grid)"){#h384479_2
.jumptemplate target="_self"} object in the collection. This parameter
gives the object stacking order, with \"1\" being on top.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## DataType {#p35254224 .heading2 fragmentid="417352"}

[MFGraphic](mfgraphic.htm "MFGraphic Object (Keigan Grid)"){#h384479_3
.jumptemplate target="_self"} (read-only).

## Remarks {#p35254226 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
