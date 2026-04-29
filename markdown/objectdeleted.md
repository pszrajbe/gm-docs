##### ObjectDeleted Event (MFMapView - Keigan Grid) {#t381793 .heading5}

The ObjectDeleted event is fired when a referenced graphic object, in a
graphic layer displayed by the control, is deleted.

## Syntax {#p35257207 .heading2 fragmentid="5002"}

`object.ObjectDeleted(objRef,theGraphic)`{.monospace}

## Elements {#p35257209 .heading2 fragmentid="321635"}

*object*

Required. The
[MFMapView](mfmapview.htm "MFMapView Object (Keigan Grid)"){#h384640
.jumptemplate target="_self"} object.

*objRef*

Required [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"}. The reference to the deleted
graphic object.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*theGraphic*

Required
[MFGraphic](mfgraphic.htm "MFGraphic Object (Keigan Grid)"){#h384479
.jumptemplate target="_self"}. A placeholder for the deleted graphic.

## Remarks {#p35257217 .heading2 fragmentid="146480"}

##  {#p35257218 .heading2 fragmentid="1"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
