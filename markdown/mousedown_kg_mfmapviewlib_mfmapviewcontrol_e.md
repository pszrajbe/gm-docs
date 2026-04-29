##### MouseDown Event (MFMapView - Keigan Grid) {#t381789 .heading5}

The MouseDown event is fired when the left mouse button is depressed
while the cursor is over the map content area and the
[Tool](tool_kg_mfmapviewlib_mfmapviewcontrol_p.htm "Tool Property (MFMapView - Keigan Grid)"){#h384681
.jumptemplate target="_self"} property is set to
[mfNoTool](mfmaptool.htm "MFMapTool Enumeration (Keigan Grid)"){#h384770
.jumptemplate target="_self"}.

## Syntax {#p35256632 .heading2 fragmentid="5002"}

`object.MouseDown(Button,Shift,x,y)`{.monospace}

## Elements {#p35256634 .heading2 fragmentid="321635"}

*object*

Required. The
[MFMapView](mfmapview.htm "MFMapView Object (Keigan Grid)"){#h384640
.jumptemplate target="_self"} object.

*Button*

Required. [![](arrowright.gif){#i388363 .expandicon
border="0"}Integer](javascript:toggleBlock('388363') "Integer"){#h388363
.expandingblocktemplate target="_self"}. Specifies the left mouse
button.

::: {#d388363 .expandingblock style="display:none"}
Integers are stored as 16-bit (2-byte) numbers ranging in value from
-32,768 to 32,767.
:::

*Shift*

Required. [![](arrowright.gif){#i388363_2 .expandicon
border="0"}Integer](javascript:toggleBlock('388363_2') "Integer"){#h388363_2
.expandingblocktemplate target="_self"}. Specifies that SHIFT/CTRL/ALT
key not pressed.

::: {#d388363_2 .expandingblock style="display:none"}
Integers are stored as 16-bit (2-byte) numbers ranging in value from
-32,768 to 32,767.
:::

*x*

Required. [![](arrowright.gif){#i389144 .expandicon
border="0"}Single](javascript:toggleBlock('389144') "Single"){#h389144
.expandingblocktemplate target="_self"} The horizontal coordinate of the
mouse position, relative to the upper left corner of the control window.

::: {#d389144 .expandingblock style="display:none"}
Single precision floating-point variables are stored as IEEE 4-byte
numbers. Values can range from -3.402823E38 to -1.401298E-45 for
negative values and from 1.401298E-45 to 3.402823E38 for positive
values.
:::

*y*

Required. [![](arrowright.gif){#i389144_2 .expandicon
border="0"}Single](javascript:toggleBlock('389144_2') "Single"){#h389144_2
.expandingblocktemplate target="_self"}. The vertical coordinate of the
mouse position, relative to the upper left corner of the control window.

::: {#d389144_2 .expandingblock style="display:none"}
Single precision floating-point variables are stored as IEEE 4-byte
numbers. Values can range from -3.402823E38 to -1.401298E-45 for
negative values and from 1.401298E-45 to 3.402823E38 for positive
values.
:::

## Remarks {#p35256645 .heading2 fragmentid="146480"}

##  {#p35256646 .heading2 fragmentid="1"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
