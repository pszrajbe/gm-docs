##### ItemByRef Property (MFConnection - GeoMedia Grid) {#t380692 .heading5}

When given an ID of a Study Area, the ItemByRef property searches the
Study Area collection for the Study Area matching the ID, and returns
the Study Area pointer to the caller.

## Syntax {#p34802138 .heading2 fragmentid="5002"}

`object.ItemByRef(RefID)`{.monospace}

## Elements {#p34802140 .heading2 fragmentid="321635"}

*object*

Required. The
[MFConnection](mfconnection.htm "MFConnection Object (GeoMedia Grid)"){#h382982
.jumptemplate target="_self"} object.

*RefID*

Required. The [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} ID of a Study Area.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

## DataType {#p34802145 .heading2 fragmentid="417352"}

[MFStudyArea](mfstudyarea.htm "MFStudyArea Object (GeoMedia Grid)"){#h382951
.jumptemplate target="_self"} (read-only).

## Remarks {#p34802147 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
