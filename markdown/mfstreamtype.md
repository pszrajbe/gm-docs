#### MFStreamType Enumeration (Keigan Grid) {#t381105 .heading4}

The MFStreamType enumeration specifies a data streaming protocol.

*mfColorRefStream*

Data are passed as color data in OLE Color format. The 32 bits are
organized into alpha, Blue, Green, and Red values.

*mfFloatStream*

Data are passed as floating-point [![](arrowright.gif){#i389144
.expandicon
border="0"}Single](javascript:toggleBlock('389144') "Single"){#h389144
.expandingblocktemplate target="_self"}-precision decimal values. Values
are converted, if necessary.

::: {#d389144 .expandingblock style="display:none"}
Single precision floating-point variables are stored as IEEE 4-byte
numbers. Values can range from -3.402823E38 to -1.401298E-45 for
negative values and from 1.401298E-45 to 3.402823E38 for positive
values.
:::

*mfIntegerStream*

Data are passed as fixed-point [![](arrowright.gif){#i388223 .expandicon
border="0"}Long](javascript:toggleBlock('388223') "Long"){#h388223
.expandingblocktemplate target="_self"} integer values. Values are
converted, if necessary.

::: {#d388223 .expandingblock style="display:none"}
Long integer variables are stored as signed 4-byte numbers.  Values can
range from -2,147,483,648 to 2,147,483,647.
:::

*mfNativeStream*

Data are passed as 32-bit quantities.

*mfRGBQuadStream*

Data are passed in a format available at C-level for getting color from
a pixel map. The 32 bits are organized into alpha, Red, Green, and Blue
values.

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
